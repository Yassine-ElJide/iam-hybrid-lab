# 02 - Postes et tiering client

Statut : en cours (phase 2 du calendrier)

Ce module couvre le cycle de vie des postes clients : jonction au domaine, placement dans l'OU de tiering correspondante, et (à venir) GPO de durcissement poste. La construction de l'annuaire lui-même (forêt, OU, comptes) est documentée dans [01-ad-core](../01-ad-core/README.md).

## VM concernées

- **WST-01** : Windows 11 Pro, poste client de test, joint au domaine `lab.local`, rangé dans `OU=Postes,OU=Tier2`

## Étapes réalisées

### Jonction de WST-01 au domaine

WST-01 n'héberge aucune zone DNS, contrairement à DC-01. Pour résoudre les enregistrements SRV de `lab.local` et trouver un contrôleur de domaine, son client DNS doit pointer vers DC-01 (pas vers lui-même, pas vers la passerelle NAT) :

```powershell
# Sur WST-01
Set-DnsClientServerAddress -InterfaceAlias "Ethernet1" -ServerAddresses 192.168.100.10

# Vérification avant de tenter le join
Resolve-DnsName lab.local
nslookup -type=srv _ldap._tcp.lab.local

# Jonction au domaine
Add-Computer -DomainName "lab.local" -Credential (Get-Credential) -Restart
```

Après redémarrage, WST-01 apparaît dans le conteneur `Computers` de `lab.local` via la console Utilisateurs et ordinateurs Active Directory sur DC-01.

![WST-01 joint au domaine lab.local](captures/preuve-wst01-join-domaine-aduc.png)

### Placement dans l'OU de tiering

Un objet ordinateur fraîchement joint atterrit par défaut dans le conteneur plat `Computers`, qui ne porte aucune information de tiering. Pour que WST-01 reçoive les futures GPO de poste standard (Tier 2), il est déplacé dans l'arborescence construite en [01-ad-core](../01-ad-core/README.md#arborescence-dou-et-modele-de-tiering-tier-012) :

```powershell
Get-ADComputer WST-01 | Move-ADObject -TargetPath "OU=Postes,OU=Tier2,DC=lab,DC=local"
```

### Test de connexion utilisateur de bout en bout

Une fois un poste joint au domaine, **par défaut Windows autorise n'importe quel utilisateur authentifié du domaine à ouvrir une session locale** sur une machine membre (pas un DC) -- ce droit vient du paramètre `Allow log on locally`, qui inclut implicitement le groupe `Authenticated Users` tant qu'aucune GPO ne vient le restreindre. C'est volontairement ouvert à ce stade : la restriction par tier viendra avec les GPO de durcissement (Jour 11-12).

Connexion testée avec le compte `amartin` (Alice Martin, `Tier2/Utilisateurs`, créé au Jour 9), au format `LAB\amartin` :

1. Windows force le changement du mot de passe initial à la première connexion, comme attendu (`-ChangePasswordAtLogon $true` posé au moment de la création du compte)
2. La session s'ouvre normalement ensuite, confirmant la chaîne complète : CSV -> compte AD créé dans la bonne OU -> authentification Kerberos -> session locale sur un poste membre du domaine

**Point de vigilance tiering, volontairement testé** : seuls des comptes `Tier2` doivent servir à se connecter à WST-01. Le compte `adm-yelj` (`Tier0/Admins`) ne doit jamais être utilisé ici, même si rien ne l'empêche techniquement pour l'instant -- exactement le risque de mouvement latéral expliqué en [01-ad-core](../01-ad-core/README.md#arborescence-dou-et-modele-de-tiering-tier-012).

![Changement de mot de passe forcé à la première connexion](captures/preuve-changement-mdp-premiere-connexion.png)
![Session ouverte avec succès sous LAB\amartin sur WST-01](captures/preuve-connexion-amartin-wst01.png)

## Étapes à venir

- GPO de poste standard appliquées sur `Tier2/Postes` (restrictions utilisateur, durcissement de base)
- GPO `Deny log on locally` pour restreindre formellement l'accès par tier
- Provisioning d'un deuxième poste pour tester la cohérence des GPO

## captures/

Captures des étapes ci-dessus.
