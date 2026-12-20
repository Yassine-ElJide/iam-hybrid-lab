# 00 - Architecture

## Hyperviseur

VMware Workstation Pro (licence gratuite usage personnel, v17.5+).

## Réseau

- Type : réseau isolé Hôte uniquement (VMware), pas de pont, pas de NAT direct sur les cartes isolées
- Plage : 192.168.100.0/24
- Chaque VM dispose en plus d'une seconde carte en NAT (VMnet8) pour les mises à jour Windows et le téléchargement d'outils. Le service DNS Server (une fois installé sur DC-01) est restreint à écouter uniquement sur l'interface isolée.

## Plan d'adressage

| VM | Rôle | OS | IP (isolé) |
|---|---|---|---|
| DC-01 | Contrôleur de domaine | Windows Server 2022 | 192.168.100.10 |
| WST-01 | Poste utilisateur | Windows 11 Pro | 192.168.100.30 |

## Décisions et déviations par rapport au plan initial

- Sous-réseau choisi : 192.168.100.0/24 (au lieu de 192.168.50.0/24 initialement envisagé).
- Convention de nommage : <rôle>-<numéro> avec tiret (DC-01, WST-01).
- Deux cartes réseau par VM plutôt qu'une bascule manuelle : une isolée (lab), une NAT (mises à jour). Choix pragmatique de lab, documenté comme tel.

## Incident résolu

Le ping croisé entre DC-01 et WST-01 échouait initialement malgré une configuration IP correcte. Cause : le pare-feu Windows bloque les requêtes ICMPv4 Echo Request entrantes par défaut. Résolu par l'ajout d'une règle dédiée (voir captures dans 01-ad-core/captures/).
