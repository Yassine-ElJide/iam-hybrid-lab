# DC-02 et replication Active Directory

## Pourquoi un deuxieme controleur de domaine

Avec un seul controleur de domaine, deux problemes concrets :

- **Pas de tolerance de panne** : si DC-01 tombe (maintenance, crash, attaque), plus personne ne peut s'authentifier ni resoudre le DNS du domaine.
- **Pas de repartition de charge** : toutes les requetes d'authentification et de resolution DNS passent par une seule machine.

PingCastle signale d'ailleurs ce manque explicitement via la regle `A-NotEnoughDC`. La solution AD native est la **replication multi-maitre** : plusieurs DC possedent chacun une copie complete et modifiable de l'annuaire, et se synchronisent automatiquement entre eux - tout changement effectue sur l'un se propage sur l'autre, dans n'importe quel sens.

## Methode choisie : clonage d'une baseline pre-promotion

Plutot que de refaire une installation Windows Server complete, DC-02 a ete cree en clonant une **baseline** - un snapshot de l'OS pris tres tot dans le projet, **avant** que DC-01 ne soit promu en controleur de domaine (OS fraichement installe, pas encore joint au domaine, pas encore de role AD DS).

**Pourquoi cette distinction est critique.** Cloner un controleur de domaine deja promu et vivant est une erreur grave et bien documentee : les deux copies partageraient le meme "invocation ID" et le meme etat de replication interne, ce qui provoque un phenomene appele **USN rollback** - les partenaires de replication croient que des changements ont deja ete repliques alors que ce n'est pas le cas, ce qui corrompt durablement la coherence de l'annuaire. Cloner un OS **pas encore promu** evite completement ce risque : on promeut nous-memes la machine clonee, une seule fois, proprement.

Avant de lancer le clonage, la nature de la baseline a ete verifiee explicitement : nom d'ordinateur encore auto-genere (`WIN-DA7VN00LOAL`, jamais renomme) et `Groupe de travail : WORKGROUP` (jamais joint a un domaine) - confirmant qu'il s'agissait bien d'un etat pre-promotion sain.

![Verification de la baseline avant clonage : nom auto-genere, jamais joint au domaine](../captures/dc02-baseline-non-promue.png)

Clone complet choisi plutot que clone lie, pour que DC-02 soit totalement independant des fichiers disque de DC-01 - important puisqu'on va plus tard tester la tolerance de panne en eteignant l'un des deux.

## Preparation reseau

DC-02 a recu une IP statique sur le reseau isole du lab (`192.168.100.11`), avec DNS pointant vers DC-01 (`192.168.100.10`).

**Piege rencontre : conflit de priorite entre 2 cartes reseau.** DC-02 avait temporairement 2 cartes (comme DC-01 a l'epoque : une sur le reseau isole, une en NAT pour l'acces internet). Resultat : `nslookup lab.local` interrogeait le mauvais serveur DNS (celui du NAT, `192.168.78.2`, qui ne connait evidemment pas `lab.local`), a cause de l'ordre de priorite des interfaces reseau de Windows.

![nslookup interroge le mauvais serveur DNS a cause de la carte NAT prioritaire](../captures/dc02-dns-conflit-priorite-cartes-reseau.png)

**Solution adoptee** : plutot que de jongler avec les metriques d'interface, la carte NAT a ete retiree completement une fois les prerequis installes (role AD DS, mises a jour) - DC-02 n'a de toute facon pas besoin d'acces internet permanent. Avec une seule carte reseau, plus d'ambiguite possible.

**Verification finale avant promotion** : au-dela du simple ping, le test pertinent est la resolution des enregistrements **SRV** qui permettent a un client de localiser un controleur de domaine :

```
nslookup -type=SRV _ldap._tcp.lab.local 192.168.100.10
```

Resultat : `svr hostname = dc-01.lab.local`, port 389 (LDAP) - exactement ce que l'assistant de promotion va chercher.

![Verification des enregistrements SRV avant de lancer la promotion](../captures/dc02-verification-srv-avant-promotion.png)

## Premiere tentative de promotion : echec instructif

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSDomainController -DomainName "lab.local" -Credential (Get-Credential) -InstallDns -SiteName "Default-First-Site-Name" -Force
```

Echec avec un message tres explicite : *"Impossible d'effectuer la jonction de domaine car le SID du domaine que vous avez tente de joindre etait identique au SID de cet ordinateur. [...] symptome d'une installation de systeme d'exploitation incorrectement clonee."*

![Echec de la premiere tentative : SID machine identique au SID du domaine](../captures/dc02-echec-promotion-sid-domaine-identique.png)

**Explication du mecanisme.** Quand une **nouvelle foret** AD est creee, le **SID du domaine devient litteralement le SID machine local du tout premier DC**, fige a cet instant precis (c'est ce qui s'est passe pour DC-01 a la creation de `lab.local`). Le SID machine d'une installation Windows est genere une seule fois, a l'installation (phase OOBE/specialize) - il ne change pas automatiquement a chaque clonage. Comme la baseline clonee pour DC-02 descendait de la **meme image source** que celle utilisee a l'origine pour creer DC-01 (avant sa promotion), DC-02 a herite d'un SID machine **identique au SID du domaine lab.local lui-meme**. Windows detecte cette collision et refuse la jonction - c'est exactement la raison d'etre de `sysprep` : regenerer un SID unique avant de reutiliser une image clonee.

## Sysprep : deuxieme obstacle, sans rapport avec l'AD

```
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown
```

Nouvel echec, cette fois totalement independant d'Active Directory : *"Package Microsoft.MicrosoftEdge.Stable [...] was installed for a user, but not provisioned for all users. This package will not function properly in the sysprep image."*

![Sysprep bloque par un paquet Microsoft Edge installe pour l'utilisateur courant uniquement](../captures/dc02-sysprep-echec-edge-appx.png)

Microsoft Edge s'etait auto-mis-a-jour et s'etait enregistre comme paquet Appx pour l'utilisateur courant seulement, ce qui bloque systematiquement la validation de sysprep (probleme tres courant et documente, sans lien avec le clonage AD). Corrige en le supprimant :

```powershell
Get-AppxPackage -AllUsers *MicrosoftEdge* | Remove-AppxPackage -AllUsers
```

Sysprep relance avec succes ensuite, regenerant un SID machine propre et unique.

## Promotion reussie

```powershell
Import-Module ADDSDeployment
Install-ADDSDomainController -DomainName "lab.local" -Credential (Get-Credential) -InstallDns -SiteName "Default-First-Site-Name" -Force
```

```
Message       : L'operation s'est deroulee avec succes.
Context       : DCPromo.General.3
RebootRequired: False
Status        : Success
```

![Promotion reussie - DC-02 redemarre pour finaliser l'installation d'AD DS](../captures/dc02-promotion-reussie.png)

Les avertissements affiches (delegation DNS pour la zone parente, algorithmes de chiffrement compatibles NTLM) sont des messages informatifs standards a toute promotion de DC, pas des echecs.

Note annexe : apres la promotion, le prompt PowerShell affiche `Administrateur.LAB` au lieu de `Administrateur` - normal, un controleur de domaine n'a plus de comptes locaux (base SAM fusionnee dans AD), et Windows suffixe le profil du compte domaine avec le nom NetBIOS pour eviter un conflit avec l'ancien profil local du meme nom.

## Verification de la replication

```powershell
repadmin /replsummary
```

```
DSA source   DC-01   diff max 05m:17s   0 / 5 echecs   0% erreur
DSA destination DC-02   diff max 05m:17s   0 / 5 echecs   0% erreur
```

0 echec dans les deux sens - replication saine.

![repadmin /replsummary : 0 echec dans les deux sens entre DC-01 et DC-02](../captures/dc02-repadmin-replsummary-ok.png)

**Preuve de propagation d'un objet**, pour valider concretement le multi-maitre plutot que de se fier uniquement aux compteurs :

```powershell
# Sur DC-01
New-ADUser -Name "test-replication" -Path "OU=Postes,OU=Tier2,DC=lab,DC=local" -Enabled $false

# Sur DC-02, quelques secondes apres
Get-ADUser -Identity "test-replication" -Server DC-02.lab.local
```

L'objet cree sur DC-01 est bien visible sur DC-02 en l'interrogeant specifiquement, DN complet et attributs identiques. `Get-ADDomainController -Filter *` confirme egalement que les deux DC sont bien listes comme controleurs de domaine (DC-02 est aussi Catalogue Global, mais ne porte aucun role FSMO - ils restent tous sur DC-01 par defaut, une repartition qu'on pourra revisiter plus tard).

![DC-02 liste comme controleur de domaine, et objet de test replique depuis DC-01](../captures/dc02-verification-dc-liste-et-replication-objet.png)

## Test de tolerance de panne

Premiere tentative imparfaite : les deux DC avaient ete eteints simultanement par erreur, ce qui ne prouve rien (sans aucun DC, rien ne peut fonctionner - la question n'est pas la). Corrige en refaisant le test avec `/force` pour eviter de lire le cache Netlogon local et forcer une vraie redecouverte a chaque fois :

```
nltest /dsgetdc:lab.local /force
```

**Etape 1 - aucun DC disponible** : `Impossible d'obtenir le nom du controleur de domaine : Status = 1355 0x54b ERROR_NO_SUCH_DOMAIN`. Comportement attendu et sain : sans aucun controleur de domaine joignable, la decouverte echoue proprement plutot que de renvoyer une fausse reponse.

**Etape 2 - DC-02 seul disponible** : la meme commande renvoie cette fois `DC-02.lab.local` (192.168.100.11), avec les indicateurs `GC DS LDAP KDC TIMESERV WRITABLE...` - DC-02 sert normalement les requetes d'authentification et de localisation a lui seul.

**Etape 3 - DC-01 revenu en ligne** : nouvelle execution avec `/force`, cette fois `DC-01.lab.local` (192.168.100.10) est renvoye, avec en plus l'indicateur `PDC` (DC-01 porte le role PDC Emulator) et `GTIMESERV` (bon serveur de temps de la foret).

![nltest /force confirme le basculement reel entre aucun DC, DC-02 seul, puis DC-01 de retour](../captures/dc02-nltest-force-basculement-reussi.png)

Les 3 etats differents obtenus avec `/force` (erreur sans DC, bascule vers DC-02, puis vers DC-01) confirment que la decouverte de controleur de domaine reagit bien en temps reel a la disponibilite effective des DC, et pas seulement a un cache local - la redondance multi-maitre fonctionne dans les deux sens.
