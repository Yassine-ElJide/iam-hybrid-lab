# Matrice attaque / défense

Synthèse à remplir au fil des phases. Chaque ligne = une attaque réellement menée dans le lab, avec son correctif et sa preuve. Détail complet de chaque ligne dans [03-attaque-ad/README.md](03-attaque-ad/README.md).

| Couche | Attaque menée | Outil | Détection / correctif | Preuve | Phase |
|---|---|---|---|---|---|
| AD / LDAP | Énumération LDAP authentifiée (bind anonyme bloqué, bind utilisateur lambda réussi -> lecture de l'annuaire complet) | ldapsearch (Kali) | Détection : Event ID 4625 (échecs de bind), Event ID 1644 (requêtes LDAP coûteuses), Microsoft Defender for Identity en environnement pro. Correction structurelle limitée (comportement voulu d'AD) ; mitigation via bit de confidentialité sur attributs sensibles et groupe Protected Users pour comptes à privilège. | 03-attaque-ad/captures/preuve-ldap-bind-anonyme-bloque.png, preuve-ldap-enumeration-authentifiee.png | 3 |
| AD / Politique de mot de passe | Découverte annexe via l'énumération ci-dessus : lockoutThreshold = 0 (aucun verrouillage de compte configuré, brute-force/password spraying possible sans blocage) | ldapsearch (découverte), Set-ADDefaultDomainPasswordPolicy (correctif) | Correctif appliqué : LockoutThreshold 5, LockoutDuration/ObservationWindow 30 min. Vérifié par re-requête LDAP post-correctif. | 03-attaque-ad/captures/preuve-correctif-lockout-policy-et-logs.png, preuve-lockout-threshold-corrige-ldap.png | 3 |
