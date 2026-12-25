# IAM Hybrid Lab

Un environnement d'identité hybride construit, attaqué et défendu couche par couche - AD on-premise, Entra ID, Keycloak, PAM, IGA, PKI, SOC - avec preuves à l'appui.

**Statut : arrêté le 2026-12-25.** Le lab s'arrête à l'état décrit ci-dessous : socle AD construit et attaqué/défendu, synchronisation Entra ID opérationnelle, fédération Keycloak en place. Les modules PAM, IGA, PKI/SOC et PRA n'ont pas été commencés.

## Pourquoi ce lab

Ce projet reproduit, à l'échelle d'un lab personnel, l'architecture d'identité d'un grand groupe. Chaque brique suit le même cycle : construire -> automatiser -> attaquer -> défendre -> documenter. L'objectif n'est pas de collectionner des outils, mais de pouvoir expliquer en entretien comment un chemin d'attaque a été trouvé, pourquoi le correctif choisi fonctionne, et prouver les deux.

Lab isolé, à usage pédagogique uniquement. Aucune donnée réelle, aucun secret réel, aucune exposition Internet. Chaque élément est explicitement étiqueté lab vs production.

## Architecture cible

| Couche | Briques | Statut |
|---|---|---|
| Annuaire central | AD DS (DC-01 + DC-02), DNS, GPO | Construit et testé (réplication, tolérance de panne) |
| Synchronisation | Entra Connect / Cloud Sync | Opérationnel (PHS) |
| Identité cloud | Entra ID (tenant gratuit) | Opérationnel |
| Fédération applicative | Keycloak (SSO SAML/OIDC) | Opérationnel (broker OIDC Entra ID) |
| Accès à privilèges | Bastion PAM | Non commencé - lab arrêté avant cette phase |
| Gouvernance | midPoint / Entra ID Governance | Non commencé - lab arrêté avant cette phase |
| PKI | AD CS / step-ca | Non commencé - lab arrêté avant cette phase |
| Supervision / SOC | Wazuh, Sysmon | Non commencé - lab arrêté avant cette phase |

## Structure du dépôt

| Dossier | Contenu |
|---|---|
| [00-architecture/](00-architecture/) | Schémas réseau, plan d'adressage, décisions |
| [01-ad-core/](01-ad-core/) | Forêt, DC, tiering/OU, provisioning, délégation, audit PingCastle |
| [02-postes/](02-postes/) | Jonction au domaine, tiering des postes |
| [03-attaque-ad/](03-attaque-ad/) | Scripts et preuves des attaques AD |
| [04-entra-hybride/](04-entra-hybride/) | Conditional Access, PIM, synchronisation |
| [05-keycloak-sso/](05-keycloak-sso/) | Docker, realm, broker OIDC Entra ID, incidents |
| [06-pam/](06-pam/) | Configuration du bastion |
| [07-iga/](07-iga/) | Cycle JML, revues d'accès |
| [08-pki-soc/](08-pki-soc/) | PKI, règles de détection |
| [09-pra-crise/](09-pra-crise/) | Runbook, tests de restauration |
| [matrice-attaque-defense.md](matrice-attaque-defense.md) | Synthèse attaque -> correctif -> preuve |

## Progression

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
- [ ] GPO de durcissement restantes (mot de passe, Protected Users, restriction de login par tier) - non réalisé, lab arrêté ici
- [ ] Filtrage par OU de la synchronisation Entra Connect - non réalisé, lab arrêté ici
- [ ] Modules PAM, IGA, PKI/SOC, PRA - non commencés, lab arrêté avant cette phase

L'historique des commits reflète l'avancement réel, jour par jour.

## Fin du lab

Ce lab s'arrête volontairement à cet état le 2026-12-25. Il couvre un cycle complet construire -> attaquer -> défendre -> documenter sur le socle AD/Entra/Keycloak (voir [03-attaque-ad](03-attaque-ad/) et [matrice-attaque-defense.md](matrice-attaque-defense.md) pour le détail des attaques menées et des correctifs appliqués). Les modules restants de l'architecture cible (PAM, IGA, PKI/SOC, PRA) n'ont pas été construits.

## À propos

Yassine El Jide - ingénieur réseau/sécurité, en montée en compétence AD/IAM (SC-300 en préparation). Ce lab accompagne ma recherche d'un poste d'expert AD/IAM.
