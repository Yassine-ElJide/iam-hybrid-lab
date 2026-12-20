# Tiering et arborescence d'OU

[Retour à l'index 01-ad-core](../README.md)

### Arborescence d'OU et modèle de tiering (Tier 0/1/2)

**Le problème que ça résout.** Par défaut, AD range tout dans deux conteneurs plats (`Users`, `Computers`) qui ne distinguent rien par niveau de sensibilité. Un admin qui gère les DC et un utilisateur lambda se retrouvent dans la même logique de rangement. Le **modèle de tiering**, formalisé par Microsoft, structure l'annuaire pour limiter le *blast radius* d'une compromission : si un poste utilisateur est infecté, l'attaquant ne doit pas pouvoir remonter jusqu'aux comptes qui administrent la forêt.

**La règle centrale du tiering :** un compte d'un tier ne doit jamais s'authentifier sur une machine d'un tier inférieur. Concrètement, un admin Tier 0 (DC) ne se connecte jamais avec son compte admin sur un poste Tier 2, même pour dépanner : si ce poste est compromis, l'attaquant peut extraire les identifiants de toute session ouverte en mémoire (credential dumping, type Mimikatz) et remonter jusqu'à la forêt entière. C'est le scénario classique de **mouvement latéral** qu'on attaquera nous-mêmes en phase 3 (attaque AD) du calendrier.

- **Tier 0** : les objets qui contrôlent entièrement la forêt -- les DC eux-mêmes, les comptes qui les administrent, et plus tard les PAW (Privileged Access Workstation, postes dédiés et durcis réservés à l'administration Tier 0)
- **Tier 1** : les serveurs applicatifs (futurs serveurs de fichiers, bases de données, Keycloak...) et les comptes de service qui les gèrent
- **Tier 2** : les postes utilisateurs standards et les comptes utilisateurs classiques

**Utilité de chaque sous-OU :**

| OU | Contenu | Pourquoi une OU dédiée |
|---|---|---|
| `Tier0/Admins` | Comptes d'administration de la forêt/du domaine | Isolés pour appliquer des GPO de restriction spécifiques (ex: interdiction de login sur Tier 1/2) et des stratégies de mot de passe renforcées |
| `Tier0/Groupes` | Groupes de sécurité donnant des droits Tier 0 | Permet de déléguer des droits d'administration de manière groupée plutôt que par compte individuel |
| `Tier0/PAW` | Postes dédiés à l'administration des DC | Un PAW n'a jamais accès à Internet ni aux emails -- réduit la surface d'attaque pour les comptes les plus sensibles |
| `Tier1/Serveurs` | Objets ordinateur des serveurs applicatifs | Sépare les GPO de durcissement serveur des GPO postes utilisateurs |
| `Tier1/ComptesServices` | Comptes utilisés par les applications/services (pas des humains) | Les comptes de service ont des besoins différents (pas d'expiration de mot de passe interactive, droits limités à une tâche) |
| `Tier1/Groupes` | Groupes de sécurité Tier 1 | Même logique que Tier0/Groupes, périmètre limité aux serveurs |
| `Tier2/Postes` | Objets ordinateur des postes utilisateurs (WST-01 ici) | GPO de poste de travail standard (restrictions utilisateur, durcissement de base) |
| `Tier2/Utilisateurs` | Comptes utilisateurs humains standards | Comptes de test créés au Jour 9 (voir plus bas) |
| `Tier2/Groupes` | Groupes de sécurité Tier 2 | Gestion des droits métier (accès fichiers, applications) sans toucher aux droits d'administration |

Le flag `-ProtectedFromAccidentalDeletion $true` sur chaque OU pose une ACL deny-delete : pratique standard en production pour éviter qu'une suppression accidentelle d'OU n'emporte toutes les sous-OU et objets avec elle.

```powershell
# OU racines
New-ADOrganizationalUnit -Name "Tier0" -Path "DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Tier1" -Path "DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Tier2" -Path "DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true

# Sous-OU Tier0
New-ADOrganizationalUnit -Name "Admins"  -Path "OU=Tier0,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Groupes" -Path "OU=Tier0,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "PAW"     -Path "OU=Tier0,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true

# Sous-OU Tier1
New-ADOrganizationalUnit -Name "Serveurs"        -Path "OU=Tier1,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "ComptesServices" -Path "OU=Tier1,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Groupes"         -Path "OU=Tier1,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true

# Sous-OU Tier2
New-ADOrganizationalUnit -Name "Postes"        -Path "OU=Tier2,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Utilisateurs"  -Path "OU=Tier2,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Groupes"       -Path "OU=Tier2,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $true
```

![Création des OU Tier0/Tier1/Tier2](../captures/preuve-creation-ou-tier-model.png)

À noter : Microsoft a fait évoluer ce modèle Tier 0/1/2 (2016) vers l'**Enterprise Access Model** (depuis ~2019), plus granulaire (Control Plane / Management Plane / Data Plane). Le tiering classique reste largement utilisé et compris, donc choisi comme base pour ce lab.

### Script idempotent de création des OU

Les commandes `New-ADOrganizationalUnit` ci-dessus plantent si on les relance (l'OU existe déjà). Un script **idempotent** vérifie l'état actuel avant d'agir : il peut être relancé à volonté sans erreur ni effet de bord. C'est le même principe que Terraform ou Ansible (convergence déclarative) -- un bon réflexe à montrer plutôt que de la simple commande ponctuelle.

Script disponible dans [`scripts/create-ou-tiering.ps1`](../scripts/create-ou-tiering.ps1). Il utilise `(Get-ADDomain).DistinguishedName` plutôt qu'un `DC=lab,DC=local` codé en dur, pour rester réutilisable sur un autre domaine. Chaque OU est vérifiée via `Get-ADOrganizationalUnit -Filter` avant création.

Testé par une double exécution : le premier run confirme que l'arborescence existante est bien détectée, le second (capture ci-dessous) confirme qu'aucune erreur n'est levée et que tout ressort en "OK - existe déjà".

![Relance idempotente du script de création des OU](../captures/preuve-script-idempotent-ou.png)
