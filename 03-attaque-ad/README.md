# 03 - Attaques AD

Statut : en cours. Première attaque menée et documentée de bout en bout (énumération LDAP). Les techniques suivantes (LLMNR/NBT-NS poisoning, Kerberoasting, AS-REP roasting, mouvement latéral, BloodHound) seront ajoutées au fur et à mesure, selon le même format.

Chaque technique est documentée en 4 points : **Quoi** (le mécanisme), **Comment** (reproduction + preuve), **Comment détecter** (point de vue défenseur, logs/outils), **Comment corriger** (correctif + preuve après correction). Le résumé synthétique de chaque ligne se retrouve aussi dans [matrice-attaque-defense.md](../matrice-attaque-defense.md).

## Mise en place : VM KALI-01 (poste attaquant)

KALI-01 simule un attaquant externe qui a accès au réseau mais aucun identifiant au départ. C'est une VM Kali Linux à part, **non jointe au domaine**, placée sur le même segment réseau isolé que DC-01 et WST-01 (même logique que les autres VM : une carte isolée pour parler aux cibles, une carte NAT pour les mises à jour `apt`).

- IP isolée : 192.168.100.50/24
- Vérification de la configuration réseau (`nmcli device status`, `ip -br a`) :

![Statut réseau Kali (nmcli, ip -br a)](captures/preuve-kali-nmcli-device-status.png)

- Test de portée vers les deux cibles avant toute attaque, pour confirmer que KALI-01 voit bien le réseau isolé :

![Ping DC-01 et WST-01 depuis Kali](captures/preuve-kali-ping-dc01-wst01.png)

Point technique : le statut `UNKNOWN` affiché par `ip -br a` sur l'interface `eth1` n'est pas une anomalie. C'est l'*operstate* du noyau Linux, et certains pilotes de cartes réseau virtuelles VMware n'implémentent pas la détection de porteuse correctement. La preuve de fonctionnement réelle est le ping (0% de perte), pas ce champ.

## Attaque #1 : Énumération LDAP (bind anonyme vs bind authentifié)

### Quoi

LDAP (le protocole qu'AD expose pour que les clients interrogent l'annuaire) accepte plusieurs types d'authentification pour une requête :
- **bind anonyme** : aucune identité fournie
- **bind simple authentifié** : identifiant + mot de passe en clair (ou via TLS)
- **bind SASL/GSSAPI** : authentification Kerberos directe (non testé ici)

Depuis Windows Server 2003 SP1, AD bloque le bind anonyme par défaut (attribut `dSHeuristics` sur l'objet de configuration de la forêt). En revanche, **tout utilisateur authentifié, même sans aucun privilège, peut par défaut lire la quasi-totalité de l'annuaire** : utilisateurs, groupes, appartenances, politiques de mot de passe du domaine, etc. Ce n'est pas un bug : AD a besoin que les postes clients puissent résoudre groupes/GPO au quotidien. Mais c'est la base de reconnaissance de tous les outils d'attaque AD modernes (BloodHound, PowerView, etc.) : un seul compte utilisateur compromis suffit à cartographier tout le domaine.

### Comment

Outil : `ldapsearch` (paquet `ldap-utils`, déjà présent sur Kali - aucune exploitation de vulnérabilité, juste l'usage normal du protocole).

**Étape 1 - bind anonyme, pour vérifier la protection par défaut :**

```bash
ldapsearch -x -H ldap://192.168.100.10 -b "dc=lab,dc=local"
```

Résultat : refusé, comme attendu.

![Bind anonyme LDAP refusé](captures/preuve-ldap-bind-anonyme-bloque.png)

**Étape 2 - bind authentifié avec un compte standard, zéro privilège (amartin, Tier2) :**

```bash
ldapsearch -x -H ldap://192.168.100.10 \
  -D "amartin@lab.local" \
  -w 'Pa@$$word' \
  -b "dc=lab,dc=local"
```

Résultat : accès complet à l'objet racine du domaine, avec des attributs qui ne devraient pas être à la portée d'un utilisateur lambda (politique de mot de passe du domaine, dont `lockoutThreshold: 0` - voir découverte annexe ci-dessous).

![Énumération LDAP authentifiée réussie](captures/preuve-ldap-enumeration-authentifiee.png)

Remarque pratique (erreur réelle rencontrée et corrigée pendant le test) : une première tentative avec un filtre `memberOf=...` a échoué avec `Invalid credentials (49)` à cause d'une faute de frappe dans le mot de passe retapé manuellement (`Pa$$word` au lieu de `Pa@$$word`) :

![Échec de bind dû à une faute de frappe](captures/preuve-ldap-bind-echec-typo.png)

Une fois le mot de passe corrigé, le bind a réussi (`result: 0 Success`) :

![Bind réussi après correction du mot de passe](captures/preuve-ldap-bind-ok-filtre-vide.png)

Cet échec illustre un point utile pour la partie détection : **chaque tentative de bind invalide génère un événement de sécurité sur DC-01**, qu'elle soit volontaire (attaque par mot de passe) ou accidentelle.

### Comment détecter

On ne peut pas empêcher structurellement un utilisateur authentifié de lire l'annuaire sans casser le fonctionnement normal d'AD. La défense repose donc sur la détection :

- **Event ID 4625** (échec de logon) sur DC-01 : plusieurs échecs rapprochés sur un même compte ou depuis une même source = signal de brute-force/password guessing.
- **Event ID 1644** (requêtes LDAP coûteuses/inhabituelles) : nécessite d'activer le niveau de diagnostic `15 Field Engineering` sur DC-01 (désactivé par défaut, car verbeux).
- En environnement professionnel, l'outil réellement utilisé pour ce type de détection est **Microsoft Defender for Identity (MDI)** : il détecte nativement les patterns de reconnaissance type BloodHound/PowerView, bien au-delà d'un simple audit de logs manuel.

### Comment corriger

Il n'existe pas de correctif qui supprime complètement ce risque sans casser AD. Les leviers réels :
- Restreindre la lecture de certains attributs sensibles via le bit de confidentialité (`searchFlags` / `fCONFIDENTIAL`).
- Mettre les comptes à privilèges dans le groupe **Protected Users** (force Kerberos AES, bloque NTLM/délégation pour ces comptes) - prévu pour `adm-yelj` dans une prochaine itération.
- Surveiller plutôt qu'interdire (voir section détection ci-dessus).

## Découverte annexe : absence de politique de verrouillage de compte

L'énumération de l'étape 2 a révélé que `lockoutThreshold: 0`, c'est-à-dire qu'**aucun verrouillage de compte n'était configuré** sur le domaine. Conséquence concrète : un attaquant peut faire du password spraying ou du brute-force sans jamais déclencher de blocage, et sans même avoir besoin d'être furtif.

Correctif appliqué immédiatement :

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity lab.local `
  -LockoutThreshold 5 `
  -LockoutDuration (New-TimeSpan -Minutes 30) `
  -LockoutObservationWindow (New-TimeSpan -Minutes 30)
```

![Correctif appliqué sur DC-01 et logs de sécurité associés](captures/preuve-correctif-lockout-policy-et-logs.png)

Preuve avant/après : en relançant la même requête LDAP authentifiée après le correctif, `lockoutThreshold` est bien passé de `0` à `5` :

![lockoutThreshold corrigé, vérifié via LDAP](captures/preuve-lockout-threshold-corrige-ldap.png)

## Étapes à venir

- LLMNR/NBT-NS poisoning (Responder) depuis KALI-01
- Mise en place du préalable Kerberoasting (SPN sur `svc-backup`) puis attaque (impacket)
- AS-REP Roasting
- Cartographie BloodHound
- Mouvement latéral (evil-winrm)
- Ajout de `adm-yelj` au groupe `Domain Admins` (écart identifié plus tôt, toujours pas corrigé) et test de son impact sur les attaques ci-dessus
