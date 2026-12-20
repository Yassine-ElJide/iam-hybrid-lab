# Provisioning des utilisateurs et correction adm-yelj

[Retour à l'index 01-ad-core](../README.md)

### CSV et création en masse des utilisateurs

**Pourquoi un CSV plutôt que des `New-ADUser` tapées à la main ?** Parce que c'est comme ça que ça se passe en entreprise : les RH exportent une liste d'arrivées depuis leur SIRH, et le provisioning IAM consomme ce fichier. Séparer la donnée (qui sont ces gens) du script (comment on les crée) permet de rejouer la création sur n'importe quel import sans retoucher le code.

CSV disponible dans [`data/utilisateurs.csv`](../data/utilisateurs.csv) : 27 comptes répartis volontairement sur les 3 tiers -- 24 utilisateurs standards (`Tier2/Utilisateurs`, départements variés : IT, Finance, RH, Commercial, Marketing, Production, Qualité, Logistique, Juridique), 1 compte admin nominatif (`adm-yelj`, dans `Tier0/Admins`, jamais confondu avec le compte `Administrateur` intégré), et 2 comptes de service (`Tier1/ComptesServices`).

Script de création dans [`scripts/create-users-from-csv.ps1`](../scripts/create-users-from-csv.ps1), idempotent lui aussi (`Get-ADUser -Filter` avant chaque création). Chaque compte reçoit un mot de passe initial avec `-ChangePasswordAtLogon $true` : le mot de passe de départ est volontairement faible mais personne ne peut l'utiliser au-delà de la première connexion.

![Sortie du script de création en masse (27 comptes)](../captures/preuve-creation-masse-utilisateurs.png)
![adm-yelj seul dans OU=Admins,OU=Tier0](../captures/preuve-adm-yelj-tier0-admins.png)

### Correction : adm-yelj n'était pas réellement admin (OU != groupe)

Point identifié en cours de route : `adm-yelj` a été créé directement dans `OU=Admins,OU=Tier0` par le script de création en masse, mais celui-ci ne définit que l'OU (`-Path`) - **une OU est purement organisationnelle, elle ne donne aucun droit**. Seule l'appartenance à un groupe (ici `Domain Admins`, affiché `Admins du domaine` sur un AD en français) accorde un privilège réel. Jusqu'à cette correction, `adm-yelj` n'était donc administrateur de rien, malgré son placement dans l'OU Tier0.

Correction appliquée :

```powershell
Add-ADGroupMember -Identity "Admins du domaine" -Members adm-yelj
```

Point technique annexe : les noms des groupes intégrés sont traduits selon la langue du serveur (`Domain Admins` -> `Admins du domaine`), mais leur identifiant réel (RID) ne change jamais - `512` pour Domain Admins, quelle que soit la langue. Une alternative indépendante de la langue :

```powershell
$domainSID = (Get-ADDomain).DomainSID.Value
Add-ADGroupMember -Identity "$domainSID-512" -Members adm-yelj
```

Vérification - `adm-yelj` apparaît maintenant aux côtés du compte `Administrateur` intégré :

![adm-yelj ajouté au groupe Admins du domaine](../captures/preuve-adm-yelj-ajoute-domain-admins.png)
