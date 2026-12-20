# Audit PingCastle - baseline et plan de remédiation

[Retour à l'index 01-ad-core](../README.md)

## Quoi et pourquoi

[PingCastle](https://www.pingcastle.com/) est l'outil de référence pour auditer la sécurité d'un Active Directory. Il analyse le domaine et produit un score de risque par catégorie (0 = parfait, plus c'est haut, pire c'est), avec un rapport détaillé et des recommandations pour chaque point soulevé. L'intérêt pour ce lab : avoir une note chiffrée et traçable, pour documenter une vraie progression (comme on l'a déjà fait à petite échelle avec `lockoutThreshold`), plutôt qu'une simple liste de bonnes intentions.

## Comment (exécution)

Sur DC-01, version gratuite téléchargée depuis [pingcastle.com](https://www.pingcastle.com/download/) (via la carte NAT), exécutée sans installation :

```powershell
.\PingCastle.exe --healthcheck --server lab.local
```

![Lancement du scan](../pingcastle/preuve-pingcastle-lancement-scan.png)
![Collecte des données du domaine](../pingcastle/preuve-pingcastle-collecte-donnees.png)

Rapport complet (HTML, interactif) : [pingcastle/rapport-pingcastle-2026-11-15.html](../pingcastle/rapport-pingcastle-2026-11-15.html)

## Résultat - baseline du 2026-11-15

**Score de risque global : 55 / 100** (le score du domaine est le maximum des 4 catégories, pas une moyenne - une seule catégorie mauvaise suffit à plomber la note globale)

![Score global](../pingcastle/preuve-pingcastle-score-global.png)

| Catégorie | Score | Règles matchées | Ce que ça couvre |
|---|---|---|---|
| Stale Objects | 40/100 | 10 / 56 | Opérations liées aux objets utilisateur/ordinateur |
| Privileged Accounts | 50/100 | 5 / 48 | Administrateurs de l'annuaire |
| Trusts | 0/100 | 0 / 12 | Relations avec d'autres domaines (non applicable, un seul domaine) |
| Anomalies | 55/100 | 14 / 77 | Points de contrôle de sécurité spécifiques |

![Matrice de risque par catégorie](../pingcastle/preuve-pingcastle-matrice-risques.png)

## Détail des règles qui comptent des points (les 0-point/informatives ne sont pas listées ici, elles sont dans le rapport complet)

### Stale Objects (40 pts)

| Règle | Points | Constat |
|---|---|---|
| S-OldNtlm | 15 | NTLMv1/LM acceptés par les DC (pas de GPO définissant le niveau d'authentification LAN Manager) |
| S-AesNotEnabled | 10 | Le compte `Administrateur` n'a pas AES activé pour Kerberos (reste sur RC4) |
| S-ADRegistration | 10 | Tout utilisateur standard peut ajouter jusqu'à 10 ordinateurs au domaine (`ms-DS-MachineAccountQuota` par défaut) |
| S-DC-SubnetMissing | 5 | Le sous-réseau 192.168.100.0/24 n'est pas déclaré dans AD Sites and Services |

### Privileged Accounts (50 pts)

| Règle | Points | Constat |
|---|---|---|
| P-Delegated | 20 | `Administrateur` et `adm-yelj` n'ont pas le flag "compte sensible, ne peut pas être délégué" |
| P-ProtectedUsers | 10 | Aucun des deux comptes admin n'est dans le groupe `Protected Users` |
| P-SchemaAdmin | 10 | Le groupe `Schema Admins` n'est pas vide (1 compte, probablement `Administrateur` par défaut) |
| P-RecycleBin | 10 | La corbeille AD (Recycle Bin) n'est pas activée |

### Anomalies (55 pts)

| Règle | Points | Constat |
|---|---|---|
| A-LAPS-Not-Installed | 15 | LAPS non déployé (déjà identifié plus tôt dans le projet) |
| A-AuditDC | 10 | La politique d'audit attendue sur les DC n'est pas en place |
| A-DC-Spooler | 10 | Le service Spooler (impression) tourne sur le DC - exploitable (PrintNightmare) |
| A-MinPwdLen | 10 | Longueur minimale de mot de passe trop faible (7, déjà repéré pendant l'attaque LDAP du module 03) |
| A-NotEnoughDC | 5 | Un seul DC - pas de redondance (DC-02 déjà prévu) |
| A-HardenedPaths | 5 | Pas de durcissement des chemins UNC (SYSVOL/NETLOGON) |

## Plan de remédiation, par ordre de priorité

Priorité donnée aux correctifs rapides et à faible risque d'abord (une commande, pas d'impact fonctionnel attendu), puis aux correctifs qui demandent plus de prudence ou une GPO.

### À faire en premier (gains rapides, faible risque) - FAIT le 2026-11-17

1. [x] **P-RecycleBin** - `Enable-ADOptionalFeature -Identity 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target lab.local` - corrigé, confirmé par le re-scan
2. [x] **S-ADRegistration** - `Set-ADDomain -Identity lab.local -Replace @{"ms-DS-MachineAccountQuota"=0}` - corrigé, confirmé par le re-scan
3. [x] **P-SchemaAdmin** - retrait via le RID (518) plutôt que le nom (voir section résultat détaillé) - corrigé, confirmé par le re-scan
4. [ ] **S-AesNotEnabled** - fait sur `Administrateur`, **pas encore sur `adm-yelj`** - règle toujours active, à corriger
5. [x] **A-DC-Spooler** - `Stop-Service -Name Spooler -Force; Set-Service -Name Spooler -StartupType Disabled` - corrigé, confirmé par le re-scan
6. [ ] **S-DC-SubnetMissing** - un sous-réseau déclaré, **mais DC-01 a 2 IP** - à vérifier/compléter

### À faire ensuite (impact fonctionnel à vérifier avant d'appliquer)

7. **A-MinPwdLen** - remonter `MinPasswordLength` (ex: 14) via `Set-ADDefaultDomainPasswordPolicy`
8. **P-Delegated + P-ProtectedUsers** (30 pts cumulés) - ajouter `adm-yelj` (et prudemment `Administrateur`) au groupe `Protected Users` - attention, ce groupe force Kerberos pur (plus de NTLM, plus de cache d'identifiants, plus de délégation) : à tester d'abord sur `adm-yelj` seul pour ne pas se retrouver bloqué
9. [x] **S-OldNtlm** - GPO "Network security: LAN Manager authentication level" -> "Send NTLMv2 response only. Refuse LM & NTLM" - corrigé le 2026-11-17, confirmé par le re-scan (voir section Palier 2)
10. **A-HardenedPaths** - GPO durcissement des chemins UNC SYSVOL/NETLOGON

### Déjà planifié ailleurs dans le projet

- [x] **A-LAPS-Not-Installed** - déployé le 2026-11-20 (voir section Palier 3), confirmé par le re-scan
- **A-NotEnoughDC** - sera résolu par le provisioning de DC-02

## Suivi de la progression

| Date | Score global | Stale | Privileged | Trusts | Anomalies | Notes |
|---|---|---|---|---|---|---|
| 2026-11-15 | 55/100 | 40/100 | 50/100 | 0/100 | 55/100 | Baseline, avant tout correctif |
| 2026-11-17 | 45/100 | 30/100 | 30/100 | 0/100 | 45/100 | Après le palier 1 (6 corrections rapides) |
| 2026-11-17 | 45/100 | **15/100** | 30/100 | 0/100 | 45/100 | Après le palier 2 (GPO durcissement NTLM) - `S-OldNtlm` corrigé, score global inchangé car plafonné par Anomalies (voir explication plus bas) |
| 2026-11-20 | **30/100** | 15/100 | 30/100 | 0/100 | **30/100** | Après le palier 3 (déploiement Windows LAPS) - `A-LAPS-Not-Installed` corrigé, **premier vrai mouvement du score global** (45 -> 30) |

![Re-scan PingCastle après le palier 1 : 45/100](../pingcastle/preuve-pingcastle-rescan-2026-11-17-45-100.png)

## Palier 1 - résultat détaillé (2026-11-17)

Les 6 corrections ont été exécutées sur DC-01, en PowerShell élevé (session Administrateur) :

![Exécution des 6 corrections sur DC-01](../captures/preuve-palier1-corrections-dc01.png)

| # | Correctif | Commande | Résultat |
|---|---|---|---|
| 1 | Corbeille AD activée | `Enable-ADOptionalFeature 'Recycle Bin Feature' ...` | OK - confirmé par `EnabledScopes` non vide |
| 2 | Quota machine à 0 | `Set-ADDomain ... ms-DS-MachineAccountQuota=0` | OK |
| 3 | Schema Admins vide | `Remove-ADGroupMember` (via le RID, voir plus bas) | OK - groupe vide, vérifié |
| 4 | AES sur Administrateur | `Set-ADUser Administrateur ... msDS-SupportedEncryptionTypes=24` | Exécuté, mais **le score ne bouge pas encore** (voir note) |
| 5 | Spooler désactivé sur le DC | `Stop-Service` + `Set-Service -StartupType Disabled` | OK |
| 6 | Sous-réseau déclaré | `New-ADReplicationSubnet` | Exécuté, mais **le score ne bouge pas encore** (voir note) |

![Vérification corbeille AD + contournement de l'accent sur Schema Admins via le RID](../captures/preuve-palier1-verif-recyclebin-et-schemaadmins-rid.png)
![Retrait d'Administrateur du groupe Schema Admins](../captures/preuve-palier1-retrait-administrateur-schema-admins.png)

**Petit aparté linguistique.** Le nom réel du groupe en français n'est ni `Schema Admins` ni l'hypothèse initiale `Admins du schéma` - c'est **`Administrateurs du schéma`**. Les deux premières tentatives ont échoué (`ObjectNotFoundException`), pas à cause d'un problème d'accent comme soupçonné au départ, mais à cause d'une mauvaise traduction. Solution retenue : utiliser le RID (518, indépendant de toute langue) plutôt que de deviner le bon nom :

```powershell
$sid = (Get-ADDomain).DomainSID.Value + "-518"
Get-ADGroupMember -Identity $sid
Remove-ADGroupMember -Identity $sid -Members Administrateur
```

**Score : 55 -> 45/100.** Le détail par catégorie confirme précisément quelles règles ont été levées :

| Catégorie | Avant | Après | Règles matchées avant/après | Explication |
|---|---|---|---|---|
| Stale Objects | 40 | 30 | 10 -> 9 | -10 pts = `S-ADRegistration` corrigé. `S-AesNotEnabled` (10 pts) et `S-DC-SubnetMissing` (5 pts) sont toujours actives malgré les commandes exécutées (voir ci-dessous) |
| Privileged Accounts | 50 | 30 | 5 -> 3 | -20 pts = `P-RecycleBin` + `P-SchemaAdmin` corrigés, les deux à 100% |
| Trusts | 0 | 0 | 0 -> 0 | Inchangé, attendu (domaine unique) |
| Anomalies | 55 | 45 | 14 -> 13 | -10 pts = `A-DC-Spooler` corrigé |

**Pourquoi AES et le sous-réseau n'ont pas encore fait bouger le score :**

- `S-AesNotEnabled` vérifie vraisemblablement **tous les comptes privilégiés**, pas seulement `Administrateur`. Comme `adm-yelj` est également membre de `Admins du domaine` et n'a pas encore AES activé, la règle reste déclenchée. À corriger : `Set-ADUser -Identity adm-yelj -Replace @{"msDS-SupportedEncryptionTypes"=24}`, puis re-vérifier.
- `S-DC-SubnetMissing` mentionnait à l'origine **2 adresses IP pour DC-01** (probablement une carte isolée + une carte NAT pour l'accès Internet, utilisée par exemple pour télécharger PingCastle). Seul un sous-réseau a été déclaré. À vérifier : `ipconfig /all` sur DC-01 pour lister toutes ses IP, puis `Get-ADReplicationSubnet -Filter *` pour confirmer que chaque IP tombe bien dans un sous-réseau déclaré - déclarer le sous-réseau manquant si besoin.

Ces deux points restent ouverts et seront vérifiés au prochain passage.

## Palier 2 - Durcissement NTLM via GPO (2026-11-17)

**Objectif.** Corriger `S-OldNtlm` (15 pts, catégorie Stale Objects) en interdisant NTLMv1 et LM sur le domaine, sans casser une authentification légitime qui en dépendrait encore.

**Méthodologie : auditer avant d'imposer.** Plutôt que de forcer directement le refus de NTLM/LM (ce qui aurait pu casser un service ou une appli qui en dépend encore sans qu'on le sache), la démarche a été en deux temps :

1. Activer l'**audit** du trafic NTLM (entrant et sortant) pendant un moment, pour observer ce qui se passe réellement sur le domaine (journal `Microsoft-Windows-NTLM/Operational`, événement 8004) sans rien bloquer.
2. Une fois le risque de casse évalué comme nul (lab isolé, aucun système legacy dépendant de NTLM/LM), **appliquer** la restriction effective.

**Bonne pratique GPO appliquée : ne jamais modifier directement la `Default Domain Policy` ou la `Default Domain Controllers Policy`** (sauf pour les réglages de mot de passe/Kerberos/audit, qui sont faits pour y vivre). À la place, une GPO dédiée `GPO-Durcissement-NTLM` a été créée et liée à la racine du domaine, pour rester réversible et isolée des autres réglages.

### Étape 1 - création de la GPO et paramètres d'audit

Dans `GPO-Durcissement-NTLM`, deux réglages d'audit ont été activés en premier :
- **Sécurité réseau : Restreindre NTLM : Auditer le trafic NTLM entrant** -> `Activer l'audit pour tous les comptes`
- **Sécurité réseau : Restreindre NTLM : Trafic NTLM sortant vers des serveurs distants** -> `Auditer tout`

![Paramètres d'audit NTLM configurés dans la GPO (vue GPMC)](../captures/preuve-gpo-ntlm-parametres-gpmc.png)
![Vue complète de l'éditeur de gestion des stratégies de groupe - options de sécurité réseau](../captures/preuve-gpo-ntlm-editeur-securite-complet.png)

### Étape 2 - application et vérification (`gpupdate` / RSOP)

Après liaison de la GPO à la racine du domaine, `gpupdate /force` a été lancé sur DC-01 et sur WST-01.

![gpupdate /force sur WST-01](../captures/preuve-gpupdate-force-wst01.png)

**Vérification RSOP sur DC-01 (scope ordinateur)** : confirmé que `GPO-Durcissement-NTLM` fait bien partie des "Objets Stratégie de groupe appliqués", aux côtés de `Default Domain Controllers Policy` et `Default Domain Policy`.

![RSOP sur DC-01 confirmant l'application de GPO-Durcissement-NTLM](../captures/preuve-rsop-dc01-gpo-ntlm-appliquee.png)

**Point de confusion rencontré et expliqué : `gpresult /r` sur WST-01 affichait `N/A`.** Ce n'était pas un échec d'application - c'est le résultat **normal** du scope **Utilisateur** (celui par défaut de `gpresult /r`) : notre GPO ne contient que des réglages de **Configuration ordinateur**, donc le scope utilisateur n'a logiquement rien à afficher.

![RSOP scope utilisateur sur WST-01 : N/A, normal car la GPO ne contient que des réglages ordinateur](../captures/preuve-rsop-wst01-scope-utilisateur-na.png)

Pour voir le bon scope, il fallait `gpresult /r /scope:computer`, qui a d'abord renvoyé "Accès refusé". Là aussi, c'est voulu : **le scope ordinateur de RSOP exige des droits d'administrateur local**, car il expose via WMI (`root\rsop`) toute la configuration de sécurité de la machine - une information sensible du point de vue reconnaissance, protégée par Windows par défaut (même logique de moindre privilège que le modèle de tiering du projet). La commande a été relancée depuis une session PowerShell élevée avec le compte **Administrateur local intégré** de WST-01 - délibérément pas `adm-yelj` (compte Tier 0), pour ne pas faire toucher un identifiant Tier 0 à une machine Tier 2, conformément à la règle de tiering du projet.

### Étape 3 - passage en mode imposé

Après la période d'audit (rapide ici, car lab isolé sans système legacy), le réglage final a été appliqué :

**Sécurité réseau : Niveau d'authentification LAN Manager** -> `Envoyer uniquement une réponse NTLMv2. Refuser LM et NTLM`

![Paramètre final : refus de LM et NTLM, NTLMv2 uniquement](../captures/preuve-gpo-ntlm-niveau-authentification-lan-manager.png)

### Étape 4 - vérification du résultat

Le rapport PingCastle re-scanné confirme deux choses :

1. **La GPO est bien vue et appliquée** - section "Security settings" du rapport, qui liste `GPO-Durcissement-NTLM` avec le réglage `LAN Manager authentication level = Send NTLMv2 response only. Refuse LM & NTLM`. Le réglage d'audit sortant (`Audit (Deny All is not enabled)`) apparaît en rouge, ce qui est **attendu et volontaire** : il reste en mode audit pour l'instant, le blocage total (Deny All) du trafic NTLM sortant sera envisagé plus tard, après une période d'observation plus longue.

![Rapport PingCastle - section Security settings confirmant la GPO NTLM](../pingcastle/preuve-pingcastle-security-settings-gpo-ntlm.png)

2. **`Stale Objects` est passé de 30/100 à 15/100** (-15 pts, exactement le poids de `S-OldNtlm`), confirmant que la règle est bien résolue. Il ne reste dans cette catégorie que `S-AesNotEnabled` (10 pts) et `S-DC-SubnetMissing` (5 pts), les deux points encore ouverts et délibérément non traités pour l'instant (voir plus haut).

![Stale Objects : 15/100 après correction de S-OldNtlm](../pingcastle/preuve-pingcastle-stale-objects-15-100.png)

**Pourquoi le score global reste à 45/100 malgré une vraie correction.** Première réaction naturelle : "le score ne bouge pas, ça n'a pas marché". En réalité si - mais le score de risque global du domaine est explicitement défini par PingCastle comme **le maximum des 4 catégories, pas une moyenne ni une somme** (texte du rapport : *"It is the maximum score of the 4 indicators and one score cannot be higher than 100"*). Avant comme après cette correction, `Anomalies` est resté à 45/100 (LAPS non déployé, audit DC, longueur de mot de passe, DC manquant, chemins UNC non durcis - voir plus haut) : c'est cette catégorie qui fixe le plafond, indépendamment de l'amélioration réelle de `Stale Objects`. Autrement dit : la correction a bien fonctionné, mais elle ne devient visible sur le score global que lorsque `Stale Objects` cesse d'être la pire catégorie - ce qui n'était déjà plus le cas avant même cette correction (`Anomalies` était déjà devant). Le prochain gain visible sur le score global viendra forcément d'une correction dans `Anomalies`.

![Rappel visuel : le score global est le maximum des 4 indicateurs, pas une moyenne](../pingcastle/preuve-pingcastle-score-maximum-4-indicateurs.png)

## Palier 3 - Déploiement de Windows LAPS (2026-11-20)

**Objectif.** Corriger `A-LAPS-Not-Installed` (15 pts, catégorie Anomalies - celle qui plafonnait le score global depuis le palier 2).

### Le problème que LAPS résout

Sur beaucoup de parcs AD, le compte **Administrateur local** de chaque poste/serveur partage **le même mot de passe partout** (image master clonée, script de provisioning identique). Conséquence directe : un attaquant qui récupère ce hash sur **une seule machine** (par exemple via Mimikatz après une compromission initiale) peut rejouer ce même hash (attaque **Pass-the-Hash**) pour se déplacer latéralement sur **tout le parc**, sans jamais avoir besoin du mot de passe en clair. C'est l'un des chemins de mouvement latéral les plus simples et les plus répandus en environnement AD.

**Ce que fait LAPS (Local Administrator Password Solution).** Chaque machine se voit attribuer un mot de passe admin local **unique, aléatoire, et changé automatiquement** à intervalle régulier (30 jours ici). Le mot de passe est stocké chiffré directement sur l'objet ordinateur dans AD, lisible uniquement par les comptes explicitement autorisés.

**Windows LAPS (version native).** Depuis Server 2022/Windows 11 (rétroportée sur les versions antérieures via mises à jour), LAPS est intégré nativement à l'OS et au schéma AD, avec chiffrement de l'attribut côté AD (`msLAPS-EncryptedPassword`) - contrairement à l'ancienne version (Microsoft LAPS, un addon séparé) qui stockait le mot de passe en clair dans un attribut, un risque si les permissions de lecture étaient mal configurées.

### Étape 1 - extension du schéma AD

Première tentative bloquée : le module `LAPS` n'était pas présent sur DC-01 (`Update-LapsADSchema` renvoyait `CommandNotFoundException`). Diagnostic : DC-01 tournait en build RTM de Server 2022 (20348), jamais mis à jour depuis l'installation - **les cmdlets LAPS natives n'ont été intégrées à l'OS qu'à partir des cumulatifs d'avril 2023**. Windows Update a été lancé et le module est apparu après redémarrage.

![Tentative initiale : module LAPS absent avant la mise à jour Windows](../captures/preuve-laps-module-absent-avant-maj-windows.png)

Deuxième blocage, inattendu : une fois le module présent, `Update-LapsADSchema` échouait avec *"L'utilisateur ne dispose pas de droits d'accès suffisants"*. Pas un bug - la **conséquence directe du palier 1** : le groupe `Schema Admins` avait été délibérément vidé (`P-SchemaAdmin`) pour réduire la surface d'attaque, et modifier le schéma AD exige d'en être membre.

![Échec de l'extension du schéma - Schema Admins est vide depuis le palier 1](../captures/preuve-laps-schema-extension-echec-droits.png)

**Solution appliquée - le bon réflexe sur un groupe Schema Admins vide par défaut** : réintégrer temporairement le compte via le RID (`$sid = (Get-ADDomain).DomainSID.Value + "-518"`), faire l'opération, puis retirer immédiatement le compte. Une première tentative a encore échoué juste après l'ajout : le **ticket Kerberos de la session en cours avait été émis avant l'ajout au groupe**, il ne reflétait donc pas encore la nouvelle appartenance.

![Deuxième échec : le token de la session ne reflète pas encore l'ajout à Schema Admins](../captures/preuve-laps-schema-extension-echec-token-non-rafraichi.png)

Une **nouvelle session** (donc un nouveau ticket Kerberos, à jour) a résolu le problème : l'extension du schéma est passée, puis le compte a été immédiatement retiré de Schema Admins pour revenir à un groupe vide.

![Extension du schéma réussie dans une nouvelle session, puis retrait immédiat de Schema Admins](../captures/preuve-laps-schema-extension-reussie-retrait-schema-admins.png)

### Étape 2 - permissions LAPS sur l'OU cible

Deux permissions distinctes accordées sur `OU=Postes,OU=Tier2` :
- **Self-permission** (`Set-LapsADComputerSelfPermission`) : chaque machine a le droit d'écrire son propre mot de passe LAPS sur son objet AD - c'est la machine elle-même qui génère et pousse la rotation.
- **Read-permission** (`Set-LapsADReadPasswordPermission`) : le groupe de délégation déjà existant `GG-Tier2-HelpDesk` a le droit de **lire** ce mot de passe quand besoin.

Première tentative avec le nom isolé du groupe (`"GG-Tier2-HelpDesk"`) rejetée - la cmdlet exige un nom pleinement qualifié :

![Erreur de format sur le nom du groupe de lecture](../captures/preuve-laps-permission-lecture-erreur-format.png)

Corrigé avec le format `DOMAINE\groupe` (`"LAB\GG-Tier2-HelpDesk"`) :

![Permission de lecture accordée avec le bon format](../captures/preuve-laps-permission-lecture-ok.png)

### Étape 3 - GPO dédiée

Même principe que pour la GPO NTLM (palier 2) : une GPO dédiée `GPO-LAPS`, liée à `OU=Postes,OU=Tier2`, plutôt que de toucher aux GPO par défaut. Paramètres configurés dans `Configuration ordinateur > Stratégies > Modèles d'administration > System > LAPS` :

- **Configurer le répertoire de sauvegarde du mot de passe** -> `Active Directory`
- **Paramètres du mot de passe** -> longueur 14, complexité élevée, âge max 30 jours
- **Nom du compte administrateur à gérer** -> laissé **Non configuré** (point de vigilance : il était initialement passé par erreur sur `Active`, ce qui aurait fait chercher à LAPS un compte au nom spécifique au lieu de gérer automatiquement, par SID, le compte `Administrateur` intégré - corrigé avant application)

![Paramètres de la GPO LAPS](../captures/preuve-laps-gpo-parametres.png)

### Étape 4 - vérification et piège du mauvais `gpupdate`

Première vérification vide : `Get-LapsADPassword -Identity WST-01 -AsPlainText` ne renvoyait rien. Cause identifiée : le `gpupdate /force` initial avait été lancé sur **DC-01** au lieu de **WST-01** - DC-01 n'étant pas dans l'OU ciblée par `GPO-LAPS`, rien n'y a été appliqué, donc rien à observer côté WST-01 non plus.

![Première vérification vide - gpupdate lancé sur la mauvaise machine (DC-01 au lieu de WST-01)](../captures/preuve-laps-verification-vide-avant-gpupdate-wst01.png)

Une fois `gpupdate /force` relancé **sur WST-01 lui-même**, la rotation s'est déclenchée immédiatement :

![Mot de passe LAPS récupéré avec succès pour WST-01](../captures/preuve-laps-mot-de-passe-recupere-wst01.png)

Champs clés du résultat : `PasswordUpdateTime` confirme que le mot de passe vient d'être généré à l'instant, `ExpirationTimestamp` fixe la prochaine rotation à 30 jours, `DecryptionStatus: Success` confirme que le compte utilisé a bien les droits de déchiffrement, et `AuthorizedDecryptor` liste `LAB\Admins du domaine` comme autorisé.

**Conséquence pratique immédiate** : le mot de passe local `Administrateur` de WST-01 connu jusque-là n'est **plus valide** - LAPS l'a déjà remplacé. Toute connexion future en Administrateur local sur WST-01 nécessite de repasser par `Get-LapsADPassword` (ou l'outil graphique équivalent) pour récupérer la valeur courante, qui elle-même change automatiquement tous les 30 jours.

### Résultat PingCastle

Le re-scan confirme `A-LAPS-Not-Installed` corrigé : `Anomalies` passe de 45/100 (13 règles) à **30/100** (12 règles), soit -15 pts - exactement le poids de la règle. Comme `Anomalies` était la catégorie qui plafonnait le score global depuis le palier 2, c'est **le premier vrai mouvement visible sur le score global** : 45 -> **30/100**.

![Re-scan PingCastle après le palier 3 : score global 30/100](../pingcastle/preuve-pingcastle-rescan-2026-11-20-30-100.png)

`Privileged Accounts` (30/100) et `Anomalies` (30/100) sont désormais à égalité comme prochain goulot d'étranglement pour continuer à faire baisser le score global.

## Glossaire - NTLM, Kerberos et les attaques qui en découlent

Plusieurs règles de ce rapport (`S-OldNtlm`, `S-AesNotEnabled`) touchent directement aux protocoles d'authentification AD. Pour comprendre *pourquoi* elles comptent, il faut distinguer NTLM et Kerberos.

**NTLM** - protocole d'authentification par défi/réponse (challenge-response), sans tiers de confiance ni ticket : le serveur envoie un défi aléatoire, le client répond en chiffrant ce défi avec le hash de son mot de passe. NTLMv1 est cryptographiquement cassable et NTLMv2, bien que plus solide, reste plus faible que Kerberos - d'où la règle `S-OldNtlm` qui vérifie qu'une GPO interdit bien NTLMv1/LM.

**Kerberos** - protocole par défaut dans AD, basé sur des tickets délivrés par le KDC (le contrôleur de domaine) :
1. Le client s'authentifie une seule fois auprès du KDC et reçoit un **TGT** (Ticket Granting Ticket), chiffré avec le hash du compte `krbtgt`.
2. Pour chaque service visé, le client présente son TGT au KDC et reçoit en retour un **TGS** (ticket de service), chiffré cette fois avec le hash du compte associé à ce service précis.
3. Le client présente directement ce TGS au service, qui le déchiffre lui-même - sans jamais recontacter le KDC.

**Attaque par relais NTLM (NTLM relay).** Un attaquant positionné entre le client et le serveur (souvent via un empoisonnement LLMNR/NBT-NS) ne casse pas le hash : il **relaie en direct**, en temps réel, le défi/réponse NTLM capturé vers une autre machine, se faisant passer pour le client authentifié. Possible parce que NTLM n'attache pas cryptographiquement de destination à sa réponse, contrairement à un ticket Kerberos.

**Kerberoasting.** Exploite l'étape 2 ci-dessus : n'importe quel compte authentifié du domaine peut légitimement demander un TGS pour n'importe quel service possédant un SPN. L'attaquant récupère ainsi des TGS pour tous les comptes de service trouvés, puis tente de **casser hors ligne** le chiffrement du ticket (= casser le mot de passe du compte de service). Aucun privilège requis pour lancer l'attaque elle-même.

**Golden Ticket.** Si l'attaquant vole le hash du compte `krbtgt` (celui qui chiffre tous les TGT du domaine), il peut forger un TGT valide pour n'importe quel utilisateur avec n'importe quels droits, sans authentification réelle. C'est pour cette raison qu'une remédiation après compromission avancée exige de réinitialiser le mot de passe `krbtgt` **deux fois**.

**Silver Ticket.** Variante plus ciblée : forger directement un TGS (pas un TGT) avec le hash d'**un seul** compte de service - plus discret (aucun contact avec le KDC lors de la forge) mais limité à ce service précis.

**Lien avec ce module.** L'AES qu'on vient d'activer sur les comptes privilégiés rend leurs tickets Kerberos résistants à un cassage hors ligne type Kerberoasting (AES >> RC4 en robustesse). `S-OldNtlm`, encore à corriger, concerne directement l'exposition au relais NTLM. Kerberoasting, AS-REP Roasting, et la fabrication de Golden/Silver Ticket restent des démonstrations pratiques prévues dans [03-attaque-ad](../../03-attaque-ad/README.md).
