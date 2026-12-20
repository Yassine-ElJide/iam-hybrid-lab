# Groupes de sécurité par tier et délégation

[Retour à l'index 01-ad-core](../README.md)

### Groupes de sécurité par tier et première délégation

**Le problème que ça résout.** On vient de mettre `adm-yelj` directement dans `Admins du domaine` - correct pour un compte Tier0, c'est sa raison d'être. Mais si chaque besoin d'administration (même mineur, comme réinitialiser un mot de passe) passe par un ajout à Domain Admins, on retombe dans le piège démontré par l'attaque LDAP du module 03 : plus il y a de comptes à privilège large, plus la surface d'attaque est grosse. Le principe de délégation AD : un besoin spécifique ne nécessite pas un privilège large, on scope le droit exactement à ce qui est nécessaire, sur l'OU nécessaire.

**Design retenu**, en s'appuyant sur les sous-OU `Groupes` déjà présentes dans chaque tier :
- `GG-Tier1-ServerAdmins` (dans `OU=Groupes,OU=Tier1`) : réservé pour l'administration des futurs serveurs Tier1 (DC-02, etc.), pas encore délégué.
- `GG-Tier2-HelpDesk` (dans `OU=Groupes,OU=Tier2`) : délégation réelle et testée - reset mot de passe + déverrouillage de compte, **uniquement sur `OU=Utilisateurs,OU=Tier2`**.

Tier0 n'a pas besoin d'un groupe supplémentaire : `Admins du domaine` est déjà le groupe de contrôle de Tier0.

Script idempotent : [scripts/create-tier-groups.ps1](../scripts/create-tier-groups.ps1).

![Création des groupes GG-Tier1-ServerAdmins et GG-Tier2-HelpDesk](../captures/preuve-creation-groupes-tier1-tier2.png)

**Délégation via `dsacls`.** `dsacls` lit et modifie directement le descripteur de sécurité (ACL) d'un objet AD - l'équivalent en ligne de commande de l'onglet Sécurité/Avancé dans ADUC. Trois droits accordés, volontairement granulaires plutôt qu'un `GenericWrite` qui ouvrirait trop de portes :

```powershell
$ouTier2Users = "OU=Utilisateurs,OU=Tier2,$((Get-ADDomain).DistinguishedName)"

dsacls $ouTier2Users /I:S /G "LAB\GG-Tier2-HelpDesk:CA;Reset Password"   # droit étendu de réinitialiser le mot de passe
dsacls $ouTier2Users /I:S /G "LAB\GG-Tier2-HelpDesk:WP;lockoutTime"     # écriture de l'attribut qui déverrouille un compte
dsacls $ouTier2Users /I:S /G "LAB\GG-Tier2-HelpDesk:WP;pwdLastSet"      # écriture de l'attribut qui force le changement de mdp à la prochaine connexion
```

`/I:S` = l'autorisation s'applique aux sous-objets (les utilisateurs de l'OU), pas seulement à l'OU elle-même. `CA` = Control Access Right (droit étendu). `WP` = Write Property (écriture d'un attribut précis).

Point important à noter sur la sortie de `dsacls` : la commande n'affiche pas seulement le droit qu'on vient d'ajouter, elle réaffiche **toute l'ACL existante de l'objet**, entrées par défaut comprises (Domain Admins, SYSTEM, Enterprise Admins, Account Operators, etc.). Rien d'anormal - c'est le comportement normal de l'outil. On y retrouve d'ailleurs une ligne qui fait écho direct à l'attaque du module 03 : `Autorisé Utilisateurs authentifiés : READ PERMISSIONS, LIST CONTENTS, READ PROPERTY, LIST OBJECT` - exactement le droit par défaut qu'on a exploité avec `ldapsearch`.

![Sortie complète de dsacls après ajout de la délégation](../captures/preuve-dsacls-delegation-ajoutee.png)

Vérification ciblée (plus lisible qu'un dump complet) :

```powershell
dsacls $ouTier2Users | Select-String "GG-Tier2-HelpDesk"
```

![Les 3 délégations confirmées pour GG-Tier2-HelpDesk](../captures/preuve-dsacls-delegation-confirmee-filtree.png)

### Preuve de fonctionnement : test positif + tests négatifs

**Protocole.** Un compte `test-helpdesk`, membre uniquement de `GG-Tier2-HelpDesk` (pas de `adm-yelj`, pour ne pas violer le tiering en testant un compte Tier0 sur un poste Tier2), connecté sur **WST-01** avec une session PowerShell non élevée. Les droits délégués via AD sont indépendants des droits locaux de la machine : pas besoin d'être administrateur du poste pour que la délégation AD fonctionne.

Trois commandes, un seul objectif : prouver que la délégation fait *exactement* ce qu'on a autorisé, ni plus ni moins.

```powershell
Import-Module ActiveDirectory

# Test positif : amartin est dans OU=Utilisateurs,OU=Tier2 -> dans le périmètre délégué
Set-ADAccountPassword -Identity amartin -Reset -NewPassword (ConvertTo-SecureString "Nouveau2026!" -AsPlainText -Force)

# Test négatif #1 : svc-backup est hors périmètre (pas dans l'OU Tier2 déléguée)
Set-ADAccountPassword -Identity svc-backup -Reset -NewPassword (ConvertTo-SecureString "Nouveau2026!" -AsPlainText -Force)

# Test négatif #2 : tentative d'auto-élévation de privilèges
Add-ADGroupMember -Identity "Admins du domaine" -Members test-helpdesk
```

**Résultat :**

| Test | Attendu | Observé |
|---|---|---|
| Reset mot de passe sur `amartin` (Tier2, dans le périmètre) | Succès | Succès, aucune erreur |
| Reset mot de passe sur `svc-backup` (hors périmètre) | Échec | `Accès refusé` - `UnauthorizedAccessException` |
| Auto-ajout à `Admins du domaine` | Échec | `Droits d'accès insuffisants` - `ADException` |

![Test positif et tests négatifs de la délégation GG-Tier2-HelpDesk depuis WST-01](../captures/preuve-delegation-tier2-helpdesk-tests.png)

**Pourquoi c'est la preuve qui compte.** N'importe qui peut accorder un droit et constater qu'il fonctionne - le vrai test d'une délégation en moindre privilège, c'est de prouver qu'elle ne déborde pas. Le test négatif #1 confirme que le scope (`OU=Utilisateurs,OU=Tier2` uniquement) est respecté. Le test négatif #2 confirme qu'aucun des 3 droits accordés (`Reset Password`, écriture de `lockoutTime`, écriture de `pwdLastSet`) ne permet, même indirectement, une élévation vers un groupe privilégié. C'est la démonstration concrète de ce que l'attaque LDAP du module 03 rend nécessaire : moins un compte a de droits larges, moins il représente de risque en cas de compromission.

Le test de délégation `GG-Tier2-HelpDesk` est donc clos : positif et négatifs tous deux confirmés.
