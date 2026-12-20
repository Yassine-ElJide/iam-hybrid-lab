# DC-02 et réplication Active Directory

## Pourquoi un deuxième contrôleur de domaine

Avec un seul contrôleur de domaine, deux problèmes concrets :

- **Pas de tolérance de panne** : si DC-01 tombe (maintenance, crash, attaque), plus personne ne peut s'authentifier ni résoudre le DNS du domaine.
- **Pas de répartition de charge** : toutes les requêtes d'authentification et de résolution DNS passent par une seule machine.

PingCastle signale d'ailleurs ce manque explicitement via la règle `A-NotEnoughDC`. La solution AD native est la **réplication multi-maître** : plusieurs DC possèdent chacun une copie complète et modifiable de l'annuaire, et se synchronisent automatiquement entre eux - tout changement effectué sur l'un se propage sur l'autre, dans n'importe quel sens.

## Méthode choisie : clonage d'une baseline pré-promotion

Plutôt que de refaire une installation Windows Server complète, DC-02 a été créé en clonant une **baseline** - un snapshot de l'OS pris très tôt dans le projet, **avant** que DC-01 ne soit promu en contrôleur de domaine (OS fraîchement installé, pas encore joint au domaine, pas encore de rôle AD DS).

**Pourquoi cette distinction est critique.** Cloner un contrôleur de domaine déjà promu et vivant est une erreur grave et bien documentée : les deux copies partageraient le même "invocation ID" et le même état de réplication interne, ce qui provoque un phénomène appelé **USN rollback** - les partenaires de réplication croient que des changements ont déjà été répliqués alors que ce n'est pas le cas, ce qui corrompt durablement la cohérence de l'annuaire. Cloner un OS **pas encore promu** évite complètement ce risque : on promeut nous-mêmes la machine clonée, une seule fois, proprement.

Avant de lancer le clonage, la nature de la baseline a été vérifiée explicitement : nom d'ordinateur encore auto-généré (`WIN-DA7VN00LOAL`, jamais renommé) et `Groupe de travail : WORKGROUP` (jamais joint à un domaine) - confirmant qu'il s'agissait bien d'un état pré-promotion sain.

![Vérification de la baseline avant clonage : nom auto-généré, jamais joint au domaine](../captures/dc02-baseline-non-promue.png)

Clone complet choisi plutôt que clone lié, pour que DC-02 soit totalement indépendant des fichiers disque de DC-01 - important puisqu'on va plus tard tester la tolérance de panne en éteignant l'un des deux.

## Préparation réseau

DC-02 a reçu une IP statique sur le réseau isolé du lab (`192.168.100.11`), avec DNS pointant vers DC-01 (`192.168.100.10`).

**Piège rencontré : conflit de priorité entre 2 cartes réseau.** DC-02 avait temporairement 2 cartes (comme DC-01 à l'époque : une sur le réseau isolé, une en NAT pour l'accès internet). Résultat : `nslookup lab.local` interrogeait le mauvais serveur DNS (celui du NAT, `192.168.78.2`, qui ne connaît évidemment pas `lab.local`), à cause de l'ordre de priorité des interfaces réseau de Windows.

![nslookup interroge le mauvais serveur DNS à cause de la carte NAT prioritaire](../captures/dc02-dns-conflit-priorite-cartes-reseau.png)

**Solution adoptée** : plutôt que de jongler avec les métriques d'interface, la carte NAT a été retirée complètement une fois les prérequis installés (rôle AD DS, mises à jour) - DC-02 n'a de toute façon pas besoin d'accès internet permanent. Avec une seule carte réseau, plus d'ambiguïté possible.

**Vérification finale avant promotion** : au-delà du simple ping, le test pertinent est la résolution des enregistrements **SRV** qui permettent à un client de localiser un contrôleur de domaine :

```
nslookup -type=SRV _ldap._tcp.lab.local 192.168.100.10
```

Résultat : `svr hostname = dc-01.lab.local`, port 389 (LDAP) - exactement ce que l'assistant de promotion va chercher.

![Vérification des enregistrements SRV avant de lancer la promotion](../captures/dc02-verification-srv-avant-promotion.png)

## Première tentative de promotion : échec instructif

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSDomainController -DomainName "lab.local" -Credential (Get-Credential) -InstallDns -SiteName "Default-First-Site-Name" -Force
```

Échec avec un message très explicite : *"Impossible d'effectuer la jonction de domaine car le SID du domaine que vous avez tenté de joindre était identique au SID de cet ordinateur. [...] symptôme d'une installation de système d'exploitation incorrectement clonée."*

![Échec de la première tentative : SID machine identique au SID du domaine](../captures/dc02-echec-promotion-sid-domaine-identique.png)

**Explication du mécanisme.** Quand une **nouvelle forêt** AD est créée, le **SID du domaine devient littéralement le SID machine local du tout premier DC**, figé à cet instant précis (c'est ce qui s'est passé pour DC-01 à la création de `lab.local`). Le SID machine d'une installation Windows est généré une seule fois, à l'installation (phase OOBE/specialize) - il ne change pas automatiquement à chaque clonage. Comme la baseline clonée pour DC-02 descendait de la **même image source** que celle utilisée à l'origine pour créer DC-01 (avant sa promotion), DC-02 a hérité d'un SID machine **identique au SID du domaine lab.local lui-même**. Windows détecte cette collision et refuse la jonction - c'est exactement la raison d'être de `sysprep` : régénérer un SID unique avant de réutiliser une image clonée.

## Sysprep : deuxième obstacle, sans rapport avec l'AD

```
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown
```

Nouvel échec, cette fois totalement indépendant d'Active Directory : *"Package Microsoft.MicrosoftEdge.Stable [...] was installed for a user, but not provisioned for all users. This package will not function properly in the sysprep image."*

![Sysprep bloqué par un paquet Microsoft Edge installé pour l'utilisateur courant uniquement](../captures/dc02-sysprep-echec-edge-appx.png)

Microsoft Edge s'était auto-mis-à-jour et s'était enregistré comme paquet Appx pour l'utilisateur courant seulement, ce qui bloque systématiquement la validation de sysprep (problème très courant et documenté, sans lien avec le clonage AD). Corrigé en le supprimant :

```powershell
Get-AppxPackage -AllUsers *MicrosoftEdge* | Remove-AppxPackage -AllUsers
```

Sysprep relancé avec succès ensuite, régénérant un SID machine propre et unique.

## Promotion réussie

```powershell
Import-Module ADDSDeployment
Install-ADDSDomainController -DomainName "lab.local" -Credential (Get-Credential) -InstallDns -SiteName "Default-First-Site-Name" -Force
```

```
Message       : L'opération s'est déroulée avec succès.
Context       : DCPromo.General.3
RebootRequired: False
Status        : Success
```

![Promotion réussie - DC-02 redémarre pour finaliser l'installation d'AD DS](../captures/dc02-promotion-reussie.png)

Les avertissements affichés (délégation DNS pour la zone parente, algorithmes de chiffrement compatibles NTLM) sont des messages informatifs standards à toute promotion de DC, pas des échecs.

Note annexe : après la promotion, le prompt PowerShell affiche `Administrateur.LAB` au lieu de `Administrateur` - normal, un contrôleur de domaine n'a plus de comptes locaux (base SAM fusionnée dans AD), et Windows suffixe le profil du compte domaine avec le nom NetBIOS pour éviter un conflit avec l'ancien profil local du même nom.

## Vérification de la réplication

```powershell
repadmin /replsummary
```

```
DSA source   DC-01   diff max 05m:17s   0 / 5 échecs   0% erreur
DSA destination DC-02   diff max 05m:17s   0 / 5 échecs   0% erreur
```

0 échec dans les deux sens - réplication saine.

![repadmin /replsummary : 0 échec dans les deux sens entre DC-01 et DC-02](../captures/dc02-repadmin-replsummary-ok.png)

**Preuve de propagation d'un objet**, pour valider concrètement le multi-maître plutôt que de se fier uniquement aux compteurs :

```powershell
# Sur DC-01
New-ADUser -Name "test-replication" -Path "OU=Postes,OU=Tier2,DC=lab,DC=local" -Enabled $false

# Sur DC-02, quelques secondes après
Get-ADUser -Identity "test-replication" -Server DC-02.lab.local
```

L'objet créé sur DC-01 est bien visible sur DC-02 en l'interrogeant spécifiquement, DN complet et attributs identiques. `Get-ADDomainController -Filter *` confirme également que les deux DC sont bien listés comme contrôleurs de domaine (DC-02 est aussi Catalogue Global, mais ne porte aucun rôle FSMO - ils restent tous sur DC-01 par défaut, une répartition qu'on pourra revisiter plus tard).

![DC-02 listé comme contrôleur de domaine, et objet de test répliqué depuis DC-01](../captures/dc02-verification-dc-liste-et-replication-objet.png)

## Test de tolérance de panne

Première tentative imparfaite : les deux DC avaient été éteints simultanément par erreur, ce qui ne prouve rien (sans aucun DC, rien ne peut fonctionner - la question n'est pas là). Corrigé en refaisant le test avec `/force` pour éviter de lire le cache Netlogon local et forcer une vraie redécouverte à chaque fois :

```
nltest /dsgetdc:lab.local /force
```

**Étape 1 - aucun DC disponible** : `Impossible d'obtenir le nom du contrôleur de domaine : Status = 1355 0x54b ERROR_NO_SUCH_DOMAIN`. Comportement attendu et sain : sans aucun contrôleur de domaine joignable, la découverte échoue proprement plutôt que de renvoyer une fausse réponse.

**Étape 2 - DC-02 seul disponible** : la même commande renvoie cette fois `DC-02.lab.local` (192.168.100.11), avec les indicateurs `GC DS LDAP KDC TIMESERV WRITABLE...` - DC-02 sert normalement les requêtes d'authentification et de localisation à lui seul.

**Étape 3 - DC-01 revenu en ligne** : nouvelle exécution avec `/force`, cette fois `DC-01.lab.local` (192.168.100.10) est renvoyé, avec en plus l'indicateur `PDC` (DC-01 porte le rôle PDC Emulator) et `GTIMESERV` (bon serveur de temps de la forêt).

![nltest /force confirme le basculement réel entre aucun DC, DC-02 seul, puis DC-01 de retour](../captures/dc02-nltest-force-basculement-reussi.png)

Les 3 états différents obtenus avec `/force` (erreur sans DC, bascule vers DC-02, puis vers DC-01) confirment que la découverte de contrôleur de domaine réagit bien en temps réel à la disponibilité effective des DC, et pas seulement à un cache local - la redondance multi-maître fonctionne dans les deux sens.
