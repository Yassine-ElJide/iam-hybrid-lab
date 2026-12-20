# Forêt, DC-01 et DNS

[Retour à l'index 01-ad-core](../README.md)

### Réseau isolé + connectivité

Carte réseau host-only configurée sur les deux VM (192.168.100.0/24, pas de DHCP, IP statiques). Le ping entre DC-01 et WST-01 échouait malgré une config IP correcte : le pare-feu Windows bloque par défaut les requêtes ICMPv4 Echo entrantes. Résolu avec une règle pare-feu locale indépendante (voir [00-architecture](../../00-architecture/README.md#incident-résolu) pour le détail de l'incident).

![Règle pare-feu ICMPv4 activée](../captures/preuve-firewall-icmpv4-active.png)
![Ping DC-01 vers WST-01](../captures/preuve-ping-dc01-vers-wst01.png)
![Ping WST-01 vers DC-01](../captures/preuve-ping-wst01-vers-dc01.png)
![Configuration carte réseau isolée](../captures/preuve-carte-reseau-isolee-hote-uniquement.png)

### Promotion de DC-01 en contrôleur de domaine

Deux étapes distinctes :

1. **Installation du rôle AD DS** (`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`) : copie les binaires du service sur le disque. À ce stade le serveur ne fait encore rien de particulier, le rôle est juste disponible.
2. **Promotion en contrôleur de domaine** (`Install-ADDSForest`) : crée la forêt `lab.local`, initialise la base d'annuaire (`NTDS.dit`, dans `C:\Windows\NTDS`), démarre les services `NTDS`, `Netlogon` et `DNS`, et configure Kerberos comme protocole d'authentification par défaut du domaine.

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

Install-ADDSForest `
  -DomainName "lab.local" `
  -DomainNetbiosName "LAB" `
  -InstallDns:$true `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "P@$$word" -AsPlainText -Force) `
  -Force:$true
```

Deux avertissements affichés pendant la promotion, non bloquants et attendus pour un lab isolé :
- algorithmes de chiffrement compatibles NT4.0 désactivés par défaut (point positif côté sécurité)
- impossible de créer une délégation DNS car aucune zone parente n'existe (normal, il n'y a pas de DNS public au-dessus de ce domaine de lab)

### Pourquoi un contrôleur de domaine, concrètement

Un DC assure 4 rôles :

- **Authentification (Kerberos)** : quand une machine du domaine ouvre une session avec un compte AD, c'est le DC qui vérifie le mot de passe et délivre un ticket Kerberos (TGT). Ce ticket sert ensuite à prouver l'identité auprès d'autres ressources sans retaper le mot de passe à chaque fois.
- **Annuaire (LDAP)** : le DC répond aux requêtes LDAP sur la base `NTDS.dit` (recherche d'utilisateurs, de groupes, d'objets).
- **Réplication** : avec plusieurs DC (DC-02 prévu plus tard dans le calendrier), chacun se réplique en continu pour garder une base identique.
- **Diffusion des GPO** : le DC distribue les stratégies de groupe aux machines du domaine.

### Pourquoi le DNS doit tourner sur le DC lui-même

Active Directory ne fonctionne pas avec un DNS générique. Pour qu'une machine trouve "où est le contrôleur de domaine pour m'authentifier", elle interroge des enregistrements **SRV** spéciaux (`_kerberos._tcp.lab.local`, `_ldap._tcp.lab.local`). Ces enregistrements n'existent que dans une zone DNS **intégrée à Active Directory**, que seul un DC héberge. D'où la nécessité de repointer le client DNS de DC-01 sur lui-même :

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet1" -ServerAddresses 127.0.0.1
```

Vérification post-promotion et post-reboot :

```powershell
Get-Service DNS, NTDS, Netlogon
Get-ADDomain
```

![Services AD actifs (DNS, NTDS, Netlogon)](../captures/preuve-services-ad-running.png)
![Sortie Get-ADDomain - forêt lab.local](../captures/preuve-get-addomain-lab-local.png)
![Client DNS de DC-01 repointé sur 127.0.0.1](../captures/preuve-dns-self-pointing-127001.png)

### Renommage en DC-01

Le serveur portait encore son nom généré automatiquement (`WIN-DA7VN0OLOAL`). Pour un contrôleur de domaine, on ne fait pas un simple `Rename-Computer` : Microsoft recommande `netdom` pour que le renommage mette à jour proprement les enregistrements DNS et Kerberos associés, sans laisser de références fantômes vers l'ancien nom dans la base AD.

```powershell
netdom computername WIN-DA7VN0OLOAL /add:DC-01.lab.local
netdom computername WIN-DA7VN0OLOAL /makeprimary:DC-01.lab.local
Restart-Computer

# après redémarrage
netdom computername DC-01.lab.local /enumerate
netdom computername DC-01.lab.local /remove:WIN-DA7VN0OLOAL.lab.local
Restart-Computer
```
