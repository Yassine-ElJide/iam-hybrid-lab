# IAM Hybrid Lab

Un environnement d'identité hybride construit, attaqué et défendu couche par couche - AD on-premise, Entra ID, Keycloak - avec preuves à l'appui.

**Statut : terminé (arrêté volontairement le 2026-12-25).** Le lab couvre un cycle complet construire -> attaquer -> défendre -> documenter sur le socle AD, la synchronisation Entra ID et la fédération Keycloak.

## Pourquoi ce lab

Ce projet reproduit, à l'échelle d'un lab personnel, l'architecture d'identité d'un grand groupe. Chaque brique suit le même cycle : construire -> automatiser -> attaquer -> défendre -> documenter. L'objectif n'est pas de collectionner des outils, mais de pouvoir expliquer en entretien comment un chemin d'attaque a été trouvé, pourquoi le correctif choisi fonctionne, et prouver les deux.

Lab isolé, à usage pédagogique uniquement. Aucune donnée réelle, aucun secret réel, aucune exposition Internet. Chaque élément est explicitement étiqueté lab vs production.

## Architecture

| Couche | Briques | Statut |
|---|---|---|
| Annuaire central | AD DS (DC-01 + DC-02), DNS, GPO | Construit et testé (réplication, tolérance de panne) |
| Synchronisation | Entra Connect / Cloud Sync | Opérationnel (PHS) |
| Identité cloud | Entra ID (tenant gratuit) | Opérationnel |
| Fédération applicative | Keycloak (SSO SAML/OIDC) | Opérationnel (broker OIDC Entra ID) |

## Structure du dépôt

| Dossier | Contenu |
|---|---|
| [00-architecture/](00-architecture/) | Schémas réseau, plan d'adressage, décisions |
| [01-ad-core/](01-ad-core/) | Forêt, DC, tiering/OU, provisioning, délégation, audit PingCastle |
| [02-postes/](02-postes/) | Jonction au domaine, tiering des postes |
| [03-attaque-ad/](03-attaque-ad/) | Scripts et preuves des attaques AD |
| [04-entra-hybride/](04-entra-hybride/) | Conditional Access, PIM, synchronisation |
| [05-keycloak-sso/](05-keycloak-sso/) | Docker, realm, broker OIDC Entra ID, incidents |
| [matrice-attaque-defense.md](matrice-attaque-defense.md) | Synthèse attaque -> correctif -> preuve |

## Ce qui a été fait

- [x] Réseau virtuel isolé + hyperviseur
- [x] DC-01 provisionné (Windows Server 2022)
- [x] WST-01 provisionné (Windows 11 Pro)
- [x] Connectivité réseau validée (pare-feu ICMP, ping croisé)
- [x] Forêt AD lab.local promue
- [x] OU et utilisateurs (modèle de tiering Tier 0/1/2, provisioning CSV)
- [x] Groupes de sécurité par tier + première délégation (dsacls)
- [x] Jonction WST-01 au domaine + test de connexion utilisateur Tier2
- [x] Première attaque documentée : énumération LDAP authentifiée (quoi/comment/détection/correction)
- [x] Premier rapport PingCastle (baseline : 55/100, plan de remédiation priorisé)
- [x] Test de délégation GG-Tier2-HelpDesk (preuve positive + négative)
- [x] Remédiation PingCastle (LAPS, durcissement NTLM) - score 55 -> 30/100
- [x] DC-02 + réplication multi-maître + test de bascule
- [x] Tenant Entra ID + serveur Entra Connect (ENTRA-01) + synchronisation PHS réussie
- [x] Keycloak déployé sur LINUX01 (Docker) + broker OIDC vers Entra ID opérationnel

L'historique des commits reflète l'avancement réel, jour par jour.

## À propos

Yassine El Jide - ingénieur réseau/sécurité, en montée en compétence AD/IAM (SC-300 en préparation). Ce lab accompagne ma recherche d'un poste d'expert AD/IAM.
