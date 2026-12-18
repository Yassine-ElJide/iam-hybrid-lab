# 04 - Identite hybride (AD on-premise <-> Microsoft Entra ID)

Statut : premiere synchronisation reussie. Tenant Entra ID gratuit cree, serveur Entra Connect provisionne, synchronisation de hachage de mot de passe (PHS) operationnelle entre `lab.local` et le tenant cloud.

## Pourquoi ce module

Le socle AD (foret `lab.local`, deux DC, tiering, durcissement) represente l'identite "on-premise". La quasi-totalite des entreprises aujourd'hui ne s'arrete pas la : elles etendent cette identite vers le cloud (Microsoft 365, Azure, SaaS federe) via une synchronisation entre l'annuaire local et Microsoft Entra ID (anciennement Azure AD). Ce module reproduit cette architecture **hybride**, brique la plus demandee dans les postes IAM actuels.

Methode choisie : **Microsoft Entra Connect Sync classique** avec **synchronisation de hachage de mot de passe (Password Hash Synchronization, PHS)** - la methode la plus repandue en entreprise, qui permet a Entra ID d'authentifier de facon autonome meme si l'AD on-premise est indisponible (contrairement a Pass-Through Authentication ou a la federation ADFS, plus complexes et reservees a des besoins specifiques).

## Creation du tenant Entra ID, sans programme developpeur M365

Le programme Microsoft 365 Developer (qui fournit normalement un tenant d'essai avec licences completes) s'est revele inaccessible : eligibilite resserree en 2026, necessitant un abonnement Visual Studio ou une adhesion ISV Success Partner Center. Contournement retenu : creation d'un tenant via un **compte Azure gratuit** (azure.microsoft.com/free), qui genere automatiquement un tenant Entra ID avec licence Free, sans dependre du programme developpeur.

Tenant obtenu : domaine principal `yassineeljide12gmail.onmicrosoft.com`, licence **Microsoft Entra ID gratuit** (suffisante pour Entra Connect Sync - P1/P2 ne sont necessaires que pour des fonctionnalites avancees comme Conditional Access ou Cloud Sync).

![Tenant Entra ID cree, vue d'ensemble du Default Directory](captures/entra-tenant-cree-vue-ensemble.png)

## Choix de la machine : reutilisation d'une baseline pre-promotion, pas un DC

Microsoft deconseille fortement d'installer Entra Connect sur un controleur de domaine : un DC ne doit faire tourner que le role AD DS (surface d'attaque minimale) et ne doit jamais avoir d'acces Internet direct - principe qu'on venait justement d'appliquer a DC-02 en lui retirant sa carte NAT. Entra Connect a au contraire besoin d'acces Internet (endpoints Microsoft) en plus de l'acces a l'AD.

Face a une contrainte reelle d'espace disque sur le poste hote, la solution retenue a ete de reutiliser un **clone lie** de la baseline pre-promotion de DC-01 (le meme type d'image que celle qui sert a creer DC-02, mais jamais promue) plutot que de provisionner une VM neuve - economie de disque, et coherent avec le principe de ne pas mettre Entra Connect sur un DC.

VM resultante : `ENTRA-01`, Windows Server 2022, membre du domaine `lab.local` (pas un DC).

**Sysprep refait.** Meme mecanisme que pour DC-02 : la baseline partageant la meme lignee de SID machine, un `sysprep /generalize /oobe /shutdown` a ete necessaire avant la jonction au domaine, avec le meme piege que precedemment (case "Generaliser" a cocher explicitement, sans quoi le SID n'est pas regenere malgre le passage par l'ecran OOBE).

## Reseau : le meme piege que DC-02, pour une raison inverse

ENTRA-01 a besoin des deux a la fois : l'acces au domaine (DNS vers `lab.local`) et l'acces Internet (endpoints Microsoft). Contrairement a DC-02 ou la solution avait ete de retirer la carte NAT, ici il fallait **garder les deux cartes** et forcer leur priorite correctement :

- Carte interne (reseau du lab) : IP statique, DNS vers DC-01, metrique basse (prioritaire)
- Carte NAT : DHCP pour la route Internet, DNS vide, metrique haute (secondaire)

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet1" -InterfaceMetric 10   # interne (lab)
Set-NetIPInterface -InterfaceAlias "Ethernet0" -InterfaceMetric 100  # NAT
```

![Apres correction des metriques, nslookup DC-01 resout correctement via 192.168.100.10](captures/entra01-metrique-interface-corrigee-nslookup-ok.png)

**Deuxieme probleme decouvert, plus subtil : redirecteurs DNS absents sur DC-01.** Une fois la priorite d'interface corrigee, toute resolution de nom **externe** (comme `entra.microsoft.com`) passait desormais par DC-01 - logique, puisque c'est la carte interne qui est prioritaire. Mais DC-01 n'avait aucun redirecteur (forwarder) DNS configure, donc il resolvait les noms externes par **root hints** (remontee complete de la hierarchie DNS, plusieurs allers-retours en cascade) plutot que par un resolveur public rapide. Mesure : **11,6 secondes** pour resoudre un simple nom externe.

```powershell
Measure-Command { Resolve-DnsName entra.microsoft.com }
# TotalSeconds : 11,65
```

![Mesure de la lenteur de resolution DNS externe avant configuration des redirecteurs](captures/entra01-dns-forwarder-manquant-11s-resolution.png)

Corrige sur DC-01 :
```powershell
Set-DnsServerForwarder -IPAddress 8.8.8.8,1.1.1.1 -PassThru
```

Un redirecteur transmet directement la requete a un resolveur public deja en cache, au lieu de reconstruire la reponse etape par etape via les serveurs racine - un seul aller-retour au lieu de 4-5.

## Incident annexe : saturation disque de l'hote

En cours de provisionnement, le disque de l'hote (ou VMware stocke les fichiers `.vmdk`) s'est retrouve totalement sature, bloquant simultanement DC-01 (a cause d'un instantane actif qui grossissait sans limite) et ENTRA-01.

![Erreur VMware : espace insuffisant sur le disque pour les fichiers VMDK de DC-01 et ENTRA-01](captures/hote-disque-sature-erreur-vmdk.png)

Resolu par nettoyage (fichiers temporaires, VM clonees obsoletes) puis fusion de l'instantane actif sur DC-01 via le Gestionnaire d'instantanes VMware - rappel que les snapshots VMware sont une cause frequente et sournoise de saturation disque sur un lab multi-VM.

## Installation de Microsoft Entra Connect Sync

Changement important a noter pour 2026 : l'installeur n'est plus distribue sur le Download Center public Microsoft, uniquement via le centre d'administration Entra (`entra.microsoft.com` -> section gestion de l'identite hybride -> "Telecharger l'agent de synchronisation Connect").

![Ecran d'accueil de l'assistant Microsoft Entra Connect Sync](captures/entra-connect-sync-assistant-bienvenue.png)

Choix fait dans l'assistant : **Personnaliser** (plutot qu'Express), pour pouvoir filtrer les OU synchronisees plus tard - Express synchronise par defaut tout l'annuaire sans distinction, ce qui n'a pas de sens vis-a-vis du modele de tiering deja mis en place (pas question d'envoyer des comptes a privileges eleves vers le cloud sans reflexion). Methode de connexion utilisateur : **Synchronisation de hachage du mot de passe**, conforme au choix initial.

### Incident 1 : compte Microsoft personnel (MSA) rejete par l'assistant

Premiere tentative de connexion avec le compte ayant cree le tenant (`yassine.eljide12@gmail.com`) : echec avec le message `AADSTS50020 - User account ... does not exist in tenant ''`.

![Erreur AADSTS50020 : le compte Microsoft personnel n'est pas reconnu par l'application Entra Connect](captures/erreur-aadsts50020-compte-msa-non-reconnu.png)

**Diagnostic, avec un detour instructif.** Le reflexe initial a ete de soupconner une erreur de frappe (Gmail ignore les points dans les adresses, ce qui a brievement fait croire que `yassineeljide12@gmail.com`, sans point, etait la bonne adresse) - mais cette hypothese s'est revelee fausse : Microsoft, contrairement a Gmail, traite les deux variantes comme des identites distinctes, et un test direct a confirme que seule la version **avec** le point correspondait a un compte Microsoft reel.

Le vrai probleme etait ailleurs : ce compte, bien qu'Administrateur General du tenant, reste un **compte Microsoft personnel (MSA)**, pas une identite "professionnelle ou scolaire" native au tenant. Certaines applications historiques comme Entra Connect n'acceptent pas toujours ce type de compte pour l'authentification, meme avec les bons droits.

**Solution retenue : creer un compte dedie, natif au tenant**, plutot que d'utiliser le compte Gmail personnel - conforme a la recommandation Microsoft pour ce role :

- Utilisateur `admin@yassineeljide12gmail.onmicrosoft.com`, cree directement dans `entra.microsoft.com`
- Role **Administrateur d'identite hybride** attribue directement a l'utilisateur (pas via un groupe - exigence specifique de ce role)

### Incident 2 : Windows Hello bloque la connexion sans materiel biometrique

Avec le nouveau compte, l'assistant a propose une authentification sans mot de passe (visage, empreinte, cle de securite) - methode par defaut sur ce compte, mais la VM ne dispose d'aucun capteur biometrique ni cle physique, bloquant la connexion indefiniment.

![L'assistant propose Windows Hello / cle de securite, indisponible sur une VM sans materiel biometrique](captures/windows-hello-bloque-sans-materiel-biometrique.png)

Resolu en choisissant l'option "Utiliser mon mot de passe" dans les options de connexion de la fenetre d'authentification.

### Incident 3 : erreur WAM NoNetwork malgre une connectivite reelle fonctionnelle

Nouvel echec, code `0xCAA80000` puis message detaille : `WAM Error Message: NoNetwork - Possible cause: no Internet connection`.

![Erreur WAM NoNetwork, avec la suggestion officielle de relancer avec /InteractiveAuth](captures/erreur-wam-nonetwork-interactiveauth.png)

Avant de suivre la suggestion, la connectivite reelle a ete verifiee explicitement pour ne pas corriger un probleme imaginaire :

```powershell
Test-NetConnection login.microsoftonline.com -Port 443
# TcpTestSucceeded : True
```

![La connectivite reseau reelle fonctionne, confirmant que l'erreur WAM est un faux positif](captures/test-netconnection-443-reussi-malgre-wam.png)

Diagnostic confirme : le composant WAM (Web Account Manager) de Windows a son propre mecanisme de detection de connectivite internet (NCSI), independant de la connectivite reelle testee par TCP - sur ce reseau a la configuration DNS/NAT particuliere, ce mecanisme se trompe. Le message d'erreur contenait lui-meme la solution documentee par Microsoft :

```powershell
cd "C:\Program Files\Microsoft Azure Active Directory Connect"
.\AzureADConnect.exe /InteractiveAuth
```

Ce commutateur force l'assistant a utiliser une fenetre de connexion web classique plutot que le broker WAM, contournant completement le faux-positif. La connexion a l'Entra ID a ensuite reussi sans probleme.

### Incident 4 : echec de connexion a l'annuaire AD, cause par un verrouillage de compte

A l'etape de connexion de la foret `lab.local`, nouvel echec : `Impossible d'etablir une connexion avec le ou les controleurs ... lab.local`, avec comme causes suggerees des identifiants incorrects ou un port LDAP (389) bloque.

![Echec de connexion a l'annuaire lab.local, avec adm-yelj comme compte fourni](captures/echec-connexion-annuaire-ldap-credentials.png)

Le port 389 a ete verifie en premier pour eliminer la piste reseau :
```powershell
Test-NetConnection DC-01.lab.local -Port 389
# TcpTestSucceeded : True
```

Port ouvert, donc probleme d'authentification. Cause la plus probable identifiee : la politique de verrouillage de compte durcie plus tot dans le projet (remediation PingCastle, `lockoutThreshold`) avait fini par verrouiller le compte `adm-yelj` apres plusieurs tentatives successives. Verification et deverrouillage :
```powershell
Get-ADUser adm-yelj -Properties LockedOut
Unlock-ADAccount adm-yelj
```

Apres deverrouillage, la connexion a l'annuaire a reussi.

![Connexion a l'annuaire lab.local etablie avec succes](captures/connexion-annuaire-lab-local-reussie.png)

### Suffixe UPN non verifie

Etape suivante : l'assistant signale que le suffixe UPN `lab.local` n'est "pas ajoute" comme domaine verifie du tenant - situation normale et inevitable, puisque `.local` est un domaine prive, non routable sur Internet, qui ne pourra jamais etre verifie publiquement (la verification de domaine passe par un enregistrement DNS public). Option cochee : **"Continuer sans faire correspondre tous les suffixes UPN a des domaines verifies"** - consequence acceptee : les comptes synchronises recoivent un nom de connexion cloud base sur le domaine verifie par defaut (`@yassineeljide12gmail.onmicrosoft.com`) plutot que `@lab.local`. En entreprise reelle, ce probleme se contourne des la conception en choisissant un vrai domaine public possede comme suffixe UPN.

### Compte de service de la foret

Un detail assume et documente ici en toute transparence : plutot que de laisser l'assistant creer un compte de service dedie a privilege minimal (`MSOL_xxx`, avec uniquement les droits de replication necessaires), l'option **"Utiliser un compte AD existant"** a ete choisie avec le compte `LAB\Administrateur`. Ce choix fonctionne pour un lab mais n'est pas une pratique a reproduire en entreprise : Entra Connect tourne alors en permanence avec un compte a pleins pouvoirs plutot qu'un compte a perimetre reduit.

## Synchronisation reussie

```
Configuration terminee. La configuration de Microsoft Entra Connect Sync a reussi.
Le processus de synchronisation a ete lance.
```

![Message de fin d'installation : configuration et synchronisation lancees avec succes](captures/entra-connect-configuration-terminee.png)

Verification quelques minutes plus tard dans `entra.microsoft.com` -> Utilisateurs -> Tous les utilisateurs : les comptes AD de `lab.local` apparaissent desormais dans l'annuaire Entra ID, avec la colonne **Synchronisation** a **Oui** - preuve que le pont entre l'AD on-premise et le cloud fonctionne reellement, par opposition au compte cloud-only `admin` (Synchronisation : Non).

![31 utilisateurs synchronises depuis lab.local vers Entra ID, colonne Synchronisation a Oui](captures/preuve-synchronisation-utilisateurs-entra-id.png)

## Bilan

Ce module a ete, de loin, le plus riche en incidents reels du projet jusqu'ici - la plupart sans rapport avec Active Directory lui-meme (comptes MSA vs comptes tenant, broker WAM Windows, disque hote sature), ce qui reflete assez fidelement la realite d'un deploiement hybride en entreprise : la difficulte n'est rarement dans la theorie de la synchronisation, mais dans l'enchainement de details d'environnement a diagnostiquer un par un.

## Etapes a venir

- Filtrage par OU de la synchronisation (actuellement tout l'annuaire est synchronise par defaut faute d'avoir configure le filtrage a l'etape prevue pour ca)
- Remplacement du compte de service `LAB\Administrateur` par un compte dedie a privilege minimal
- Test d'authentification cote utilisateur final sur le portail Entra ID avec un compte synchronise
- Activation de l'authentification unique transparente (Seamless SSO) pour les postes joints au domaine
- Exploration de Conditional Access en mode rapport (necessite une licence P1, a activer en essai)
