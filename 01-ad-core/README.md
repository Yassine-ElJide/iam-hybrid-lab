# 01 - AD Core

Statut : en cours (phase 1 du calendrier)

Ce module couvre le cœur de l'annuaire : forêt, contrôleur de domaine, arborescence d'OU/tiering, et cycle de vie des comptes (OU, groupes, utilisateurs). La gestion des postes clients (jonction au domaine, GPO postes) est documentée séparément dans [02-postes](../02-postes/README.md).

## VM concernées

- **DC-01** (ex WIN-DA7VN0OLOAL, renommé) : Windows Server 2022, contrôleur de domaine, PDC Emulator
- **DC-02** (clone d'une baseline pré-promotion, sysprepé) : Windows Server 2022, deuxième contrôleur de domaine, réplication multi-maître avec DC-01

## Documentation détaillée

Le détail de chaque étape est réparti dans plusieurs documents pour rester lisible :

1. [Forêt, DC-01 et DNS](docs/01-foret-et-dc.md) - réseau isolé, promotion en contrôleur de domaine, pourquoi un DC, DNS, renommage
2. [Tiering et arborescence d'OU](docs/02-tiering-et-ou.md) - modèle Tier 0/1/2, script idempotent de création des OU
3. [Provisioning des utilisateurs](docs/03-provisioning-utilisateurs.md) - création en masse via CSV, correction adm-yelj (OU != groupe)
4. [Groupes de sécurité par tier et délégation](docs/04-groupes-et-delegation.md) - GG-Tier1-ServerAdmins, GG-Tier2-HelpDesk, délégation dsacls
5. [Audit PingCastle - baseline et plan de remédiation](docs/05-audit-pingcastle.md) - score de risque initial (55/100), paliers de remédiation (NTLM, LAPS), progression jusqu'à 30/100
6. [DC-02 et réplication Active Directory](docs/06-dc02-replication.md) - clonage d'une baseline pré-promotion, piège du SID de domaine identique, sysprep, promotion, vérification de la réplication et test de bascule

## Étapes à venir

- Re-scanner avec PingCastle après le provisioning de DC-02 pour confirmer la correction de A-NotEnoughDC
- GPO de durcissement restantes (mot de passe, Protected Users, chemins UNC durcis)
- Nettoyer l'enregistrement DNS fantôme de DC-01 (ancienne IP NAT) identifié pendant le déploiement de DC-02

## captures/

Captures brutes et annotées des étapes ci-dessus.

## scripts/

Scripts idempotents réutilisables pour reconstruire cette partie du lab.

## data/

Jeux de données (CSV) consommés par les scripts.

## pingcastle/

Rapports d'audit PingCastle (HTML complet + captures), un par date de scan, pour suivre la progression du score dans le temps.
