# 04 - Identité hybride (AD on-premise <-> Microsoft Entra ID)

Statut : première synchronisation réussie. Tenant Entra ID gratuit créé, serveur Entra Connect provisionné, synchronisation de hachage de mot de passe (PHS) opérationnelle entre `lab.local` et le tenant cloud.

## Pourquoi ce module

Le socle AD (forêt `lab.local`, deux DC, tiering, durcissement) représente l'identité "on-premise". La quasi-totalité des entreprises aujourd'hui ne s'arrête pas là : elles étendent cette identité vers le cloud (Microsoft 365, Azure, SaaS fédéré) via une synchronisation entre l'annuaire local et Microsoft Entra ID (anciennement Azure AD). Ce module reproduit cette architecture **hybride**, brique la plus demandée dans les postes IAM actuels.

Méthode choisie : **Microsoft Entra Connect Sync classique** avec **synchronisation de hachage de mot de passe (Password Hash Synchronization, PHS)** - la méthode la plus répandue en entreprise, qui permet à Entra ID d'authentifier de façon autonome même si l'AD on-premise est indisponible (contrairement à Pass-Through Authentication ou à la fédération ADFS, plus complexes et réservées à des besoins spécifiques).

## Création du tenant Entra ID, sans programme développeur M365

Le programme Microsoft 365 Developer (qui fournit normalement un tenant d'essai avec licences complètes) s'est révélé inaccessible : éligibilité resserrée en 2026, nécessitant un abonnement Visual Studio ou une adhésion ISV Success Partner Center. Contournement retenu : création d'un tenant via un **compte Azure gratuit** (azure.microsoft.com/free), qui génère automatiquement un tenant Entra ID avec licence Free, sans dépendre du programme développeur.

Tenant obtenu : domaine principal `yassineeljide12gmail.onmicrosoft.com`, licence **Microsoft Entra ID gratuit** (suffisante pour Entra Connect Sync - P1/P2 ne sont nécessaires que pour des fonctionnalités avancées comme Conditional Access ou Cloud Sync).

![Tenant Entra ID créé, vue d'ensemble du Default Directory](captures/entra-tenant-cree-vue-ensemble.png)

## Choix de la machine : réutilisation d'une baseline pré-promotion, pas un DC

Microsoft déconseille fortement d'installer Entra Connect sur un contrôleur de domaine : un DC ne doit faire tourner que le rôle AD DS (surface d'attaque minimale) et ne doit jamais avoir d'accès Internet direct - principe qu'on venait justement d'appliquer à DC-02 en lui retirant sa carte NAT. Entra Connect a au contraire besoin d'accès Internet (endpoints Microsoft) en plus de l'accès à l'AD.

Face à une contrainte réelle d'espace disque sur le poste hôte, la solution retenue a été de réutiliser un **clone lié** de la baseline pré-promotion de DC-01 (le même type d'image que celle qui sert à créer DC-02, mais jamais promue) plutôt que de provisionner une VM neuve - économie de disque, et cohérent avec le principe de ne pas mettre Entra Connect sur un DC.

VM résultante : `ENTRA-01`, Windows Server 2022, membre du domaine `lab.local` (pas un DC).

**Sysprep refait.** Même mécanisme que pour DC-02 : la baseline partageant la même lignée de SID machine, un `sysprep /generalize /oobe /shutdown` a été nécessaire avant la jonction au domaine, avec le même piège que précédemment (case "Généraliser" à cocher explicitement, sans quoi le SID n'est pas régénéré malgré le passage par l'écran OOBE).

## Réseau : le même piège que DC-02, pour une raison inverse

ENTRA-01 a besoin des deux à la fois : l'accès au domaine (DNS vers `lab.local`) et l'accès Internet (endpoints Microsoft). Contrairement à DC-02 où la solution avait été de retirer la carte NAT, ici il fallait **garder les deux cartes** et forcer leur priorité correctement :

- Carte interne (réseau du lab) : IP statique, DNS vers DC-01, métrique basse (prioritaire)
- Carte NAT : DHCP pour la route Internet, DNS vide, métrique haute (secondaire)

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet1" -InterfaceMetric 10   # interne (lab)
Set-NetIPInterface -InterfaceAlias "Ethernet0" -InterfaceMetric 100  # NAT
```

![Après correction des métriques, nslookup DC-01 résout correctement via 192.168.100.10](captures/entra01-metrique-interface-corrigee-nslookup-ok.png)

**Deuxième problème découvert, plus subtil : redirecteurs DNS absents sur DC-01.** Une fois la priorité d'interface corrigée, toute résolution de nom **externe** (comme `entra.microsoft.com`) passait désormais par DC-01 - logique, puisque c'est la carte interne qui est prioritaire. Mais DC-01 n'avait aucun redirecteur (forwarder) DNS configuré, donc il résolvait les noms externes par **root hints** (remontée complète de la hiérarchie DNS, plusieurs allers-retours en cascade) plutôt que par un résolveur public rapide. Mesure : **11,6 secondes** pour résoudre un simple nom externe.

```powershell
Measure-Command { Resolve-DnsName entra.microsoft.com }
# TotalSeconds : 11,65
```

![Mesure de la lenteur de résolution DNS externe avant configuration des redirecteurs](captures/entra01-dns-forwarder-manquant-11s-resolution.png)

Corrigé sur DC-01 :
```powershell
Set-DnsServerForwarder -IPAddress 8.8.8.8,1.1.1.1 -PassThru
```

Un redirecteur transmet directement la requête à un résolveur public déjà en cache, au lieu de reconstruire la réponse étape par étape via les serveurs racine - un seul aller-retour au lieu de 4-5.

## Incident annexe : saturation disque de l'hôte

En cours de provisionnement, le disque de l'hôte (où VMware stocke les fichiers `.vmdk`) s'est retrouvé totalement saturé, bloquant simultanément DC-01 (à cause d'un instantané actif qui grossissait sans limite) et ENTRA-01.

![Erreur VMware : espace insuffisant sur le disque pour les fichiers VMDK de DC-01 et ENTRA-01](captures/hote-disque-sature-erreur-vmdk.png)

Résolu par nettoyage (fichiers temporaires, VM clonées obsolètes) puis fusion de l'instantané actif sur DC-01 via le Gestionnaire d'instantanés VMware - rappel que les snapshots VMware sont une cause fréquente et sournoise de saturation disque sur un lab multi-VM.

## Installation de Microsoft Entra Connect Sync

Changement important à noter pour 2026 : l'installeur n'est plus distribué sur le Download Center public Microsoft, uniquement via le centre d'administration Entra (`entra.microsoft.com` -> section gestion de l'identité hybride -> "Télécharger l'agent de synchronisation Connect").

![Écran d'accueil de l'assistant Microsoft Entra Connect Sync](captures/entra-connect-sync-assistant-bienvenue.png)

Choix fait dans l'assistant : **Personnaliser** (plutôt qu'Express), pour pouvoir filtrer les OU synchronisées plus tard - Express synchronise par défaut tout l'annuaire sans distinction, ce qui n'a pas de sens vis-à-vis du modèle de tiering déjà mis en place (pas question d'envoyer des comptes à privilèges élevés vers le cloud sans réflexion). Méthode de connexion utilisateur : **Synchronisation de hachage du mot de passe**, conforme au choix initial.

### Incident 1 : compte Microsoft personnel (MSA) rejeté par l'assistant

Première tentative de connexion avec le compte ayant créé le tenant (`yassine.eljide12@gmail.com`) : échec avec le message `AADSTS50020 - User account ... does not exist in tenant ''`.

![Erreur AADSTS50020 : le compte Microsoft personnel n'est pas reconnu par l'application Entra Connect](captures/erreur-aadsts50020-compte-msa-non-reconnu.png)

**Diagnostic, avec un détour instructif.** Le réflexe initial a été de soupçonner une erreur de frappe (Gmail ignore les points dans les adresses, ce qui a brièvement fait croire que `yassineeljide12@gmail.com`, sans point, était la bonne adresse) - mais cette hypothèse s'est révélée fausse : Microsoft, contrairement à Gmail, traite les deux variantes comme des identités distinctes, et un test direct a confirmé que seule la version **avec** le point correspondait à un compte Microsoft réel.

Le vrai problème était ailleurs : ce compte, bien qu'Administrateur Général du tenant, reste un **compte Microsoft personnel (MSA)**, pas une identité "professionnelle ou scolaire" native au tenant. Certaines applications historiques comme Entra Connect n'acceptent pas toujours ce type de compte pour l'authentification, même avec les bons droits.

**Solution retenue : créer un compte dédié, natif au tenant**, plutôt que d'utiliser le compte Gmail personnel - conforme à la recommandation Microsoft pour ce rôle :

- Utilisateur `admin@yassineeljide12gmail.onmicrosoft.com`, créé directement dans `entra.microsoft.com`
- Rôle **Administrateur d'identité hybride** attribué directement à l'utilisateur (pas via un groupe - exigence spécifique de ce rôle)

### Incident 2 : Windows Hello bloque la connexion sans matériel biométrique

Avec le nouveau compte, l'assistant a proposé une authentification sans mot de passe (visage, empreinte, clé de sécurité) - méthode par défaut sur ce compte, mais la VM ne dispose d'aucun capteur biométrique ni clé physique, bloquant la connexion indéfiniment.

![L'assistant propose Windows Hello / clé de sécurité, indisponible sur une VM sans matériel biométrique](captures/windows-hello-bloque-sans-materiel-biometrique.png)

Résolu en choisissant l'option "Utiliser mon mot de passe" dans les options de connexion de la fenêtre d'authentification.

### Incident 3 : erreur WAM NoNetwork malgré une connectivité réelle fonctionnelle

Nouvel échec, code `0xCAA80000` puis message détaillé : `WAM Error Message: NoNetwork - Possible cause: no Internet connection`.

![Erreur WAM NoNetwork, avec la suggestion officielle de relancer avec /InteractiveAuth](captures/erreur-wam-nonetwork-interactiveauth.png)

Avant de suivre la suggestion, la connectivité réelle a été vérifiée explicitement pour ne pas corriger un problème imaginaire :

```powershell
Test-NetConnection login.microsoftonline.com -Port 443
# TcpTestSucceeded : True
```

![La connectivité réseau réelle fonctionne, confirmant que l'erreur WAM est un faux positif](captures/test-netconnection-443-reussi-malgre-wam.png)

Diagnostic confirmé : le composant WAM (Web Account Manager) de Windows a son propre mécanisme de détection de connectivité internet (NCSI), indépendant de la connectivité réelle testée par TCP - sur ce réseau à la configuration DNS/NAT particulière, ce mécanisme se trompe. Le message d'erreur contenait lui-même la solution documentée par Microsoft :

```powershell
cd "C:\Program Files\Microsoft Azure Active Directory Connect"
.\AzureADConnect.exe /InteractiveAuth
```

Ce commutateur force l'assistant à utiliser une fenêtre de connexion web classique plutôt que le broker WAM, contournant complètement le faux-positif. La connexion à Entra ID a ensuite réussi sans problème.

### Incident 4 : échec de connexion à l'annuaire AD, causé par un verrouillage de compte

À l'étape de connexion de la forêt `lab.local`, nouvel échec : `Impossible d'établir une connexion avec le ou les contrôleurs de domaine pour le domaine lab.local`, avec comme causes suggérées des identifiants incorrects ou un port LDAP (389) bloqué.

![Échec de connexion à l'annuaire lab.local, avec adm-yelj comme compte fourni](captures/echec-connexion-annuaire-ldap-credentials.png)

Le port 389 a été vérifié en premier pour éliminer la piste réseau :
```powershell
Test-NetConnection DC-01.lab.local -Port 389
# TcpTestSucceeded : True
```

Port ouvert, donc problème d'authentification. Cause la plus probable identifiée : la politique de verrouillage de compte durcie plus tôt dans le projet (remédiation PingCastle, `lockoutThreshold`) avait fini par verrouiller le compte `adm-yelj` après plusieurs tentatives successives. Vérification et déverrouillage :
```powershell
Get-ADUser adm-yelj -Properties LockedOut
Unlock-ADAccount adm-yelj
```

Après déverrouillage, la connexion à l'annuaire a réussi.

![Connexion à l'annuaire lab.local établie avec succès](captures/connexion-annuaire-lab-local-reussie.png)

### Suffixe UPN non vérifié

Étape suivante : l'assistant a signalé que le suffixe UPN `lab.local` n'est "pas ajouté" comme domaine vérifié du tenant - situation normale et inévitable, puisque `.local` est un domaine privé, non routable sur Internet, qui ne pourra jamais être vérifié publiquement (la vérification de domaine passe par un enregistrement DNS public). Option cochée : **"Continuer sans faire correspondre tous les suffixes UPN à des domaines vérifiés"** - conséquence acceptée : les comptes synchronisés reçoivent un nom de connexion cloud basé sur le domaine vérifié par défaut (`@yassineeljide12gmail.onmicrosoft.com`) plutôt que `@lab.local`. En entreprise réelle, ce problème se contourne dès la conception en choisissant un vrai domaine public possédé comme suffixe UPN.

### Compte de service de la forêt

Un détail assumé et documenté ici en toute transparence : plutôt que de laisser l'assistant créer un compte de service dédié à privilège minimal (`MSOL_xxx`, avec uniquement les droits de réplication nécessaires), l'option **"Utiliser un compte AD existant"** a été choisie avec le compte `LAB\Administrateur`. Ce choix fonctionne pour un lab mais n'est pas une pratique à reproduire en entreprise : Entra Connect tourne alors en permanence avec un compte à pleins pouvoirs plutôt qu'un compte à périmètre réduit.

## Synchronisation réussie

```
Configuration terminée. La configuration de Microsoft Entra Connect Sync a réussi.
Le processus de synchronisation a été lancé.
```

![Message de fin d'installation : configuration et synchronisation lancées avec succès](captures/entra-connect-configuration-terminee.png)

Vérification quelques minutes plus tard dans `entra.microsoft.com` -> Utilisateurs -> Tous les utilisateurs : les comptes AD de `lab.local` apparaissent désormais dans l'annuaire Entra ID, avec la colonne **Synchronisation** à **Oui** - preuve que le pont entre l'AD on-premise et le cloud fonctionne réellement, par opposition au compte cloud-only `admin` (Synchronisation : Non).

![31 utilisateurs synchronisés depuis lab.local vers Entra ID, colonne Synchronisation à Oui](captures/preuve-synchronisation-utilisateurs-entra-id.png)

## Bilan

Ce module a été, de loin, le plus riche en incidents réels du projet jusqu'ici - la plupart sans rapport avec Active Directory lui-même (comptes MSA vs comptes tenant, broker WAM Windows, disque hôte saturé), ce qui reflète assez fidèlement la réalité d'un déploiement hybride en entreprise : la difficulté n'est que rarement dans la théorie de la synchronisation, mais dans l'enchaînement de détails d'environnement à diagnostiquer un par un.

## Étapes à venir

- Filtrage par OU de la synchronisation (actuellement tout l'annuaire est synchronisé par défaut faute d'avoir configuré le filtrage à l'étape prévue pour ça)
- Remplacement du compte de service `LAB\Administrateur` par un compte dédié à privilège minimal
- Test d'authentification côté utilisateur final sur le portail Entra ID avec un compte synchronisé
- Activation de l'authentification unique transparente (Seamless SSO) pour les postes joints au domaine
- Exploration de Conditional Access en mode rapport (nécessite une licence P1, à activer en essai)
