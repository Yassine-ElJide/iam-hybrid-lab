# 05 - Keycloak SSO (fédération OIDC avec Entra ID)

Statut : Keycloak déployé en conteneur sur `LINUX01`, realm dédié `lab_local_sso` créé, fédération OIDC (brokering) avec le tenant Entra ID opérationnelle de bout en bout - connexion testée avec succès via le compte Entra ID jusqu'à la console de compte Keycloak.

## Pourquoi ce module

Le socle AD (forêt `lab.local`) et le module hybride (synchronisation vers Entra ID) couvrent l'identité d'annuaire. En entreprise, les applications elles-mêmes ne parlent presque jamais directement à l'annuaire : elles s'authentifient via un **Identity Provider (IdP) applicatif**, qui expose des protocoles standards (OIDC, SAML) et centralise le SSO vers un parc hétérogène d'applications internes et SaaS. Keycloak est l'implémentation open-source de référence de ce rôle, largement utilisée en entreprise là où un IdP commercial (Okta, Auth0, Entra ID lui-même en mode applicatif) n'est pas retenu.

Objectif de ce module : déployer Keycloak comme **broker** - c'est-à-dire un IdP qui ne gère pas lui-même les mots de passe, mais délègue l'authentification à un IdP externe déjà existant (ici, le tenant Entra ID du module 04) via le protocole OpenID Connect. C'est exactement le modèle utilisé quand une entreprise veut exposer une authentification unifiée à des applications tierces sans dupliquer ses comptes Entra ID dans chaque outil.

## Docker : installation sur LINUX01

Keycloak est distribué officiellement comme image conteneur (`quay.io/keycloak/keycloak`) - il n'existe pas d'installeur "classique" supporté pour une installation directement sur l'hôte. Docker est donc un prérequis, pas un choix de confort.

### Pourquoi un conteneur plutôt qu'une installation native

Un conteneur isole le processus Keycloak (et sa JVM Quarkus) du reste du système : pas de dépendances Java à gérer manuellement sur l'hôte, démarrage/arrêt/mise à jour reproductibles par une seule commande, et le même `docker-compose.yml` peut être rejoué à l'identique en cas de réinstallation. C'est aussi, très concrètement, la manière dont Keycloak est déployé dans l'écrasante majorité des environnements de production réels.

### Provisionnement de LINUX01

`LINUX01` est une VM Ubuntu Server 24.04 LTS dédiée à ce rôle (distincte des DC et de WST-01). Installation standard via l'installeur Ubuntu Server (ici à l'étape de sélection du modèle de clavier) :

![Étape de sélection du modèle de clavier dans l'installeur Ubuntu Server](captures/installeur-ubuntu-selection-clavier.png)

Réseau ensuite configuré en IP statique sur le réseau interne du lab :

![Configuration de l'interface réseau ens37 en IP statique dans le netplan de LINUX01](captures/linux01-netplan-config-ens37.png)

```bash
sudo netplan apply
```

![Avant/après l'application du netplan : l'interface ens37 passe de link-local à 192.168.100.20/24](captures/linux01-netplan-avant-apres-apply.png)

Vérification rapide de l'espace disque disponible avant d'y installer Docker et la pile Keycloak/PostgreSQL :

![Vérification de l'espace disque disponible (df -h) et du partitionnement (lsblk) sur LINUX01](captures/linux01-disque-df-lsblk.png)

Première connexion SSH depuis le poste de travail, confirmant l'accès distant à la VM :

![Première connexion SSH à LINUX01 (ubuntu@192.168.78.133), bannière de bienvenue Ubuntu 24.04](captures/linux01-premiere-connexion-ssh.png)

Le service SSH n'était pas actif par défaut sur l'image utilisée - vérification et activation explicites avant de pouvoir s'y connecter depuis l'extérieur :

![Vérification de l'état du service SSH (inactive/dead) avant activation explicite](captures/linux01-ssh-status-avant-activation.png)

### Installation du moteur Docker

Suivant la procédure officielle Docker (dépôt APT dédié, plutôt que le paquet `docker.io` d'Ubuntu, en retard de version) :

```bash
sudo apt install -y ca-certificates curl gnupg
```

![Installation des prérequis (ca-certificates, curl, gnupg) avant l'ajout du dépôt Docker officiel](captures/linux01-apt-install-prerequis-docker.png)

Puis ajout de la clé GPG et du dépôt officiel Docker, et installation de `docker-ce`, `docker-ce-cli`, `containerd.io` et du plugin `docker-compose-plugin`. Vérification finale avec l'image de test officielle :

```bash
sudo docker run hello-world
```

![Sortie de "docker run hello-world" confirmant que l'installation Docker fonctionne correctement](captures/linux01-docker-hello-world.png)

## Inscription de l'application Entra ID (`keycloack-broker`)

Avant de configurer Keycloak, Entra ID doit connaître Keycloak comme une application cliente autorisée à demander des jetons OIDC. Cela passe par une **inscription d'application** (App Registration) dans le même tenant que celui créé et synchronisé au module 04 (`yassineeljide12gmail.onmicrosoft.com`) :

![Vue d'ensemble du tenant Default Directory utilisé, même tenant que celui du module 04](captures/entra-tenant-default-directory-overview.png)

Un détail qui vaut la peine d'être noté : Entra ID propose deux chemins visuellement différents pour arriver au même résultat - soit directement via **Inscriptions d'applications -> Nouvelle inscription**, soit via **Applications d'entreprise -> Créer votre propre application**, en choisissant l'option "Inscrire une application à intégrer à Microsoft Entra ID" :

![Dialogue "Créer votre propre application" depuis la galerie Applications d'entreprise](captures/entra-creer-propre-application-dialog.png)

Les deux chemins convergent en réalité vers le **même objet sous-jacent** : une inscription d'application (avec son ID d'application et ID d'objet) qui apparaît à la fois dans "Inscriptions d'applications" et, une fois consentie, comme principal de service dans "Applications d'entreprise". C'est une source fréquente de confusion pour qui découvre Entra ID - les deux blades ne sont que deux vues du même objet, pas deux objets distincts.

Formulaire d'inscription rempli pour `keycloack-broker` (type de compte : compte à un seul tenant) :

![Formulaire d'inscription de l'application keycloack-broker dans Entra ID](captures/entra-inscrire-application-keycloak-broker-form.png)

Vue d'ensemble de l'application d'entreprise une fois créée, avec son ID d'application (`149bf0d9-94ed-4cdc-a689-...`) et son ID d'objet :

![Vue d'ensemble de l'application d'entreprise keycloack-broker, avec ID d'application et ID d'objet](captures/entra-enterprise-app-vue-ensemble.png)

### Création du secret client

Keycloak s'authentifiera auprès d'Entra ID avec un couple **Client ID / Client Secret** (flux "confidential client", adapté à un IdP serveur qui peut garder un secret, par opposition à une application mobile ou SPA qui ne le pourrait pas en toute sécurité).

Première tentative bloquée par un manque de permissions sur le compte utilisé à ce moment-là :

![Panneau Certificats & secrets inaccessible, bandeau rouge signalant des permissions insuffisantes](captures/entra-secret-client-bloque-permissions-insuffisantes.png)

Une fois les permissions corrigées, création du secret avec une description explicite et une durée d'expiration de 180 jours (volontairement courte - une bonne pratique à reproduire en entreprise plutôt qu'un secret "jamais expirant") :

![Dialogue de création d'un nouveau secret client, description keycloack-prod, expiration 180 jours](captures/entra-ajouter-secret-client-dialog.png)

Secret créé avec succès :

![Secret client keycloack-prod créé, valeur et ID de secret affichés (valeur masquée ici)](captures/entra-secret-client-cree-keycloak-prod.png)

**Piège classique documenté ici volontairement** : Entra ID affiche côte à côte, dans le même tableau, la **Valeur** du secret et son **ID de secret** - deux chaînes qui se ressemblent superficiellement mais n'ont rien à voir. La Valeur est le secret à utiliser pour l'authentification OIDC ; l'ID de secret n'est qu'un identifiant de gestion (pour révoquer ou renouveler ce secret précis parmi plusieurs). Confondre les deux lors de la configuration de Keycloak a été, concrètement, l'une des causes de l'incident 3 ci-dessous.

## Déploiement de Keycloak + PostgreSQL via Docker Compose

Keycloak nécessite une base de données pour stocker realms, utilisateurs, clients et configuration des IdP - PostgreSQL a été choisi (option recommandée par la documentation officielle pour un usage au-delà d'un simple test H2 en mémoire).

```bash
mkdir ~/keycloak-stack && cd ~/keycloak-stack
nano docker-compose.yml
docker compose up -d
```

Contenu du `docker-compose.yml` utilisé (deux services, un réseau et un volume dédiés) :

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: changeme
    volumes:
      - keycloak-db:/var/lib/postgresql/data
    networks:
      - keycloak-net

  keycloak:
    image: quay.io/keycloak/keycloak:latest
    command: start-dev
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: changeme
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: changeme
    ports:
      - "8080:8080"
    depends_on:
      - postgres
    networks:
      - keycloak-net

networks:
  keycloak-net:
volumes:
  keycloak-db:
```

Note assumée : `start-dev` (mode développement, sans TLS devant Keycloak) est utilisé ici parce que le lab tourne en HTTP interne sans reverse proxy devant Keycloak - en production, Keycloak tourne derrière un reverse proxy TLS et en mode `start` (durci), jamais en `start-dev` exposé directement.

```bash
docker compose logs -f keycloak
```

Téléchargement des images (PostgreSQL 16 et Keycloak) en cours :

![Docker Compose en train de télécharger les images postgres et keycloak (7/21 étapes)](captures/linux01-docker-compose-up-pulling.png)

Puis démarrage complet des deux conteneurs :

![Docker Compose démarre les deux conteneurs (postgres, keycloak) avec succès](captures/linux01-docker-compose-up-termine.png)

Les logs du conteneur Keycloak confirment le démarrage et la création d'un **administrateur temporaire** à partir des variables d'environnement :

![Logs de démarrage de Keycloak : création d'un utilisateur admin temporaire, démarrage réussi en 21s](captures/keycloak-logs-bootstrap-admin-temporaire.png)

À noter dans ces mêmes logs : Keycloak signale explicitement que `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD` sont **dépréciées** au profit de `KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD` - toujours fonctionnels dans cette version mais à migrer avant une prochaine montée de version majeure.

## Première connexion et création d'un administrateur permanent

Connexion à la console Keycloak (`http://192.168.78.133:8080`) avec l'admin temporaire : un bandeau jaune rappelle explicitement qu'il s'agit d'un compte **temporaire**, à remplacer par un compte permanent avant toute utilisation durable.

![Console Keycloak du realm master, bandeau jaune signalant un administrateur temporaire](captures/keycloak-master-realm-admin-temporaire-banner.png)

Un utilisateur permanent `kcadmin` a été créé dans le realm `master`, avec le rôle `admin` attribué explicitement via l'onglet Rôle mapping (plutôt que de continuer à utiliser le compte temporaire, qui n'est pas conçu pour un usage durable) :

![Utilisateur kcadmin, onglet Rôle mapping, rôle admin assigné](captures/keycloak-kcadmin-role-admin-assigne.png)

Première tentative de connexion avec ce nouveau compte rejetée (identifiants incorrects saisis lors du tout premier test) - corrigé simplement en ressaisissant les bons identifiants :

![Page de connexion Keycloak rejetant une première tentative de connexion avec kcadmin](captures/keycloak-login-page-invalid-credentials-kcadmin.png)

Suppression de l'administrateur temporaire prévue une fois `kcadmin` validé comme remplacement fonctionnel (voir Étapes à venir).

## Création du realm `lab_local_sso`

Un **realm** Keycloak est un espace d'administration isolé (utilisateurs, clients, IdP, politiques propres) - utiliser un realm dédié plutôt que le realm `master` (réservé à l'administration de Keycloak lui-même) est la pratique standard pour héberger la configuration applicative.

![Dialogue de création de realm, nom lab_local_sso](captures/keycloak-create-realm-lab-local-sso-dialog.png)

![Notification de création réussie, realm lab_local_sso visible dans la liste des realms gérés](captures/keycloak-realm-lab-local-sso-cree.png)

## Configuration de l'Identity Provider OIDC vers Entra ID

Dans le realm `lab_local_sso`, ajout d'un fournisseur d'identité de type **OpenID Connect v1.0** parmi les options proposées par Keycloak :

![Liste des types de fournisseurs d'identité disponibles dans Keycloak (OpenID Connect v1.0, Microsoft, etc.)](captures/keycloak-identity-providers-liste-tuiles.png)

![Formulaire vierge d'ajout d'un fournisseur OpenID Connect, alias "oidc" par défaut](captures/keycloak-add-oidc-provider-formulaire-vide.png)

Une première ébauche de ce formulaire, ouverte alors que Keycloak était encore joint via l'adresse IP directe de LINUX01 (avant la mise en place du tunnel SSH documentée à l'incident 1 ci-dessous) :

![Même formulaire OIDC vierge, ouvert avant la correction de l'accès via IP directe](captures/keycloak-add-oidc-provider-mauvaise-ip-formulaire-vide.png)

Keycloak génère automatiquement une **Redirect URI** à renseigner côté Entra ID (`.../realms/lab_local_sso/broker/entra-id/endpoint`), et permet de renseigner un unique endpoint de découverte OIDC plutôt que de saisir manuellement chaque URL (autorisation, jeton, déconnexion, JWKS) :

```
https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration
```

Keycloak résout ce endpoint et pré-remplit automatiquement l'ensemble des URLs Microsoft correspondantes - cette capacité de découverte automatique est l'un des intérêts concrets du standard OIDC par rapport à une configuration SAML, où chaque URL doit généralement être saisie ou importée via métadonnées XML séparément.

![Formulaire OIDC rempli : alias entra-id, endpoint de découverte valide (coche verte), Client ID renseigné](captures/keycloak-oidc-provider-entra-id-formulaire-rempli.png)

Création réussie, avec les URLs Microsoft (autorisation, jeton, déconnexion, userinfo) déjà renseignées automatiquement par la découverte :

![Fournisseur OIDC entra-id créé avec succès, URLs Microsoft pré-remplies via la découverte automatique](captures/keycloak-oidc-provider-entra-id-cree-succes.png)

## Incidents et diagnostics (saga de mise en service du broker)

Cette section documente, sans enjolivement, l'enchaînement réel de pannes rencontrées avant d'obtenir une fédération fonctionnelle - volontairement laissé en l'état car c'est ce travail de diagnostic, plus que la configuration elle-même, qui constitue l'essentiel de la valeur pédagogique de ce module.

### Incident 1 : redirect_uri refusée car ni HTTPS ni localhost

**Quoi.** Première tentative de test du broker : Entra ID refuse la redirection vers l'URI générée par Keycloak, qui pointait vers l'IP du lab (`http://192.168.78.133:8080/...`).

![Erreur Entra ID : l'URI de redirection doit commencer par HTTPS ou localhost](captures/entra-erreur-redirect-uri-https-localhost-requis.png)

**Comment.** Entra ID (comme la quasi-totalité des IdP OIDC modernes) interdit par défaut les redirect URI en HTTP brut sur une adresse IP ou un nom de domaine quelconque - seules les URI en `https://` ou en `http://localhost` (et variantes 127.0.0.1) sont acceptées sans configuration additionnelle, pour empêcher qu'un jeton d'autorisation soit intercepté en clair sur le réseau.

**Détecter.** Message d'erreur explicite au moment de l'ajout de l'URI de redirection dans l'inscription d'application - pas besoin d'outillage spécifique, Entra ID bloque la saisie elle-même.

**Corriger.** Plutôt que de mettre en place un certificat TLS pour un lab interne (disproportionné ici), un **tunnel SSH local** a été établi depuis le poste Windows vers LINUX01, pour que Keycloak soit joignable via `http://localhost:8080` du point de vue du navigateur qui effectue la redirection OIDC :

```powershell
ssh -L 8080:localhost:8080 ubuntu@192.168.78.133
```

![Tunnel SSH établi depuis PowerShell, redirection du port local 8080 vers LINUX01](captures/windows-tunnel-ssh-powershell.png)

Une fois l'accès effectué via `http://localhost:8080` plutôt que via l'IP directe, l'URI de redirection a pu être acceptée par Entra ID.

À titre de référence, la page de connexion standard du realm `master` (ici accédée directement via l'IP de LINUX01, avant le passage par le tunnel) :

![Page de connexion Keycloak du realm master](captures/keycloak-login-page-master-realm.png)

![URI de redirection localhost acceptée par Entra ID après mise en place du tunnel SSH](captures/entra-redirect-uri-localhost-configure.png)

En entreprise, ce problème ne se pose pas de la même manière : Keycloak est systématiquement exposé derrière un nom de domaine avec certificat TLS valide, rendant l'URI nativement conforme sans artifice de tunnel.

### Incident 2 : confusion répétée entre Secret ID et Secret Value

**Quoi.** Après config du Client Secret dans Keycloak avec la valeur copiée depuis Entra ID, la fédération échouait systématiquement dès la première tentative de connexion, avec une erreur générique Keycloak côté navigateur :

![Erreur Keycloak générique "Unexpected error when authenticating with identity provider" lors de la première tentative](captures/keycloak-broker-error-unexpected-identity-provider.png)

**Comment.** Comme noté plus haut, le tableau des secrets clients Entra ID affiche **Valeur** et **ID de secret** sur la même ligne, avec un bouton de copie pour chacun - une copie du mauvais champ produit un secret syntaxiquement plausible (même format de chaîne) mais fonctionnellement invalide, sans qu'aucune erreur de saisie ne soit visible à l'œil nu.

**Détecter.** Logs du conteneur Keycloak montrant un rejet répété de type `AADSTS7000215: Invalid client secret provided` lors de l'échange du code d'autorisation contre un jeton.

**Corriger.** Re-copie attentive, champ par champ, de la colonne **Valeur** (et non **ID de secret**) vers le champ Client Secret de Keycloak. Cet incident, plus que les autres, illustre pourquoi un diagnostic fiable passe par l'isolation de chaque variable (voir incident 4) plutôt que par une nouvelle tentative "à l'aveugle".

### Incident 3 : mauvais realm utilisé lors de la reconfiguration du fournisseur OIDC

**Quoi.** Après suppression et recréation du fournisseur d'identité pour repartir d'une configuration propre, le bouton de connexion "entra-id" avait disparu de la page de connexion Keycloak.

![Page de connexion Keycloak : le bouton entra-id n'apparaît plus après la recréation](captures/keycloak-bouton-entra-id-visible-login-page.png)

**Comment.** Le fournisseur avait été recréé en étant, par inattention, toujours positionné sur le realm **`master`** au lieu de `lab_local_sso` - visible a posteriori dans l'URI de redirection générée, qui contenait `realms/master/broker/entra-id/endpoint` au lieu de `realms/lab_local_sso/...`.

![Détails du fournisseur recréé, redirect URI contenant par erreur realms/master au lieu de lab_local_sso](captures/keycloak-oidc-provider-mauvais-realm-master-redirect-uri.png)

**Détecter.** Comparaison directe de l'URI de redirection affichée par Keycloak avec celle attendue (et déjà enregistrée côté Entra ID) - une simple inspection visuelle a suffi une fois l'hypothèse du bon realm envisagée.

**Corriger.** Suppression du fournisseur mal créé, puis recréation en vérifiant explicitement, avant toute saisie, que le realm actif dans la console Keycloak était bien `lab_local_sso`. Le bouton de connexion "entra-id" est réapparu immédiatement sur la page de connexion du realm concerné.

Même après cette correction de realm, une nouvelle tentative de connexion a d'abord échoué avec la même erreur générique - confirmant que le problème de realm n'était qu'une cause parmi plusieurs, et qu'une autre restait à isoler :

![Nouvelle erreur Keycloak après correction du realm, signe qu'une seconde cause restait à diagnostiquer](captures/keycloak-broker-error-apres-echec-kcadmin.png)

### Incident 4 : secret toujours invalide - isolation par appel direct à l'endpoint token Microsoft

**Quoi.** Même après correction du realm, les logs continuaient à renvoyer la même erreur `AADSTS7000215` sur un secret qui semblait pourtant correctement recopié.

**Comment.** À ce stade, deux hypothèses restaient en concurrence sans moyen simple de les départager en passant uniquement par Keycloak : soit le Client Secret restait mal recopié quelque part dans la chaîne (console Keycloak, kcadm, UI), soit le secret généré côté Entra ID était lui-même corrompu ou expiré dès sa création - deux causes radicalement différentes mais produisant exactement le même symptôme.

**Détecter.** Plutôt que de continuer à modifier la configuration Keycloak par tâtonnement, le secret a été testé **indépendamment de Keycloak**, par un appel direct en `curl` à l'endpoint `/oauth2/v2.0/token` de Microsoft avec le flux `client_credentials` :

```bash
curl -X POST https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token \
  -d "client_id=<client-id>" \
  -d "scope=https://graph.microsoft.com/.default" \
  -d "client_secret=<client-secret>" \
  -d "grant_type=client_credentials"
```

Ce test isole une seule variable à la fois : si Microsoft refuse le secret dans cet appel minimal, hors de toute dépendance à Keycloak, le problème est garanti côté secret et non côté configuration du broker.

À noter au passage : un réflexe de vider le cache du navigateur entre deux tentatives a, une fois, fait réapparaître la même erreur après qu'une correction semblait avoir fonctionné - rappel qu'il ne faut pas confondre une amélioration réelle avec un simple effet de cache navigateur masquant encore le vrai problème sous-jacent :

![Erreur de fédération réapparue après un vidage de cache navigateur, illustrant un faux positif possible](captures/keycloak-broker-error-apres-cache-vide.png)

**Corriger.** Le premier test a échoué avec la même erreur `AADSTS7000215`, confirmant que le secret lui-même était en cause. Un **nouveau secret** a été généré depuis Entra ID, et - pour éliminer complètement tout risque de transcription (copier-coller fautif, caractère perdu lors d'une lecture de capture d'écran) - **tapé directement dans le terminal par l'opérateur**, plutôt que relayé via une capture d'écran. Le même test `curl` a alors retourné un `access_token` valide, confirmant que le nouveau secret fonctionnait indépendamment de Keycloak. Ce secret valide a ensuite été appliqué au fournisseur d'identité Keycloak via la CLI d'administration `kcadm.sh`, pour plus de fiabilité qu'une saisie dans l'interface web :

```bash
docker exec -it keycloak-stack-keycloak-1 /opt/keycloak/bin/kcadm.sh config credentials \
  --server http://localhost:8080 --realm master --user admin --password changeme

docker exec -it keycloak-stack-keycloak-1 /opt/keycloak/bin/kcadm.sh get identity-provider/instances -r lab_local_sso
```

![Sortie de kcadm.sh listant les fournisseurs d'identité configurés dans le realm lab_local_sso](captures/linux01-kcadm-get-identity-provider-instances.png)

```bash
docker exec -it keycloak-stack-keycloak-1 /opt/keycloak/bin/kcadm.sh update identity-provider/instances/entra-id \
  -r lab_local_sso -s 'config.clientSecret=<nouveau-secret>'
```

![Mise à jour du client secret du fournisseur entra-id via kcadm.sh](captures/linux01-kcadm-update-client-secret.png)

### Connexion réussie

Après cette dernière correction, la connexion via le bouton "entra-id" a pu être menée à son terme : écran de consentement Microsoft (autorisations demandées par l'application `keycloack-broker`) :

![Écran de consentement Microsoft listant les autorisations demandées par keycloack-broker](captures/microsoft-consentement-autorisations-demandees.png)

Puis passage par l'écran d'authentification sans mot de passe proposé par défaut (passkey) :

![Écran Microsoft proposant une authentification sans mot de passe (passkey) après le consentement](captures/microsoft-ecran-passkey-post-authentification.png)

Et formulaire de revue du profil proposé par Keycloak lors de ce tout premier lien entre le compte Entra ID et un compte local Keycloak (first broker login) :

![Formulaire Keycloak de revue des informations de profil lors du tout premier lien de compte (first broker login)](captures/keycloak-first-broker-login-review-profile.png)

Arrivée finale sur la **console de compte Keycloak**, connecté en tant qu'utilisateur Entra ID fédéré ("admin lab") plutôt qu'en tant que compte Keycloak local - preuve que la fédération OIDC fonctionne de bout en bout :

![Console de compte Keycloak atteinte avec succès, utilisateur connecté via le broker Entra ID (admin lab)](captures/keycloak-account-console-connexion-broker-reussie.png)

## Bilan

Comme le module Entra hybride, ce module a été dominé par le diagnostic plus que par la configuration elle-même : la mise en place du fournisseur OIDC en soi tient en quelques champs, mais atteindre une fédération réellement fonctionnelle a demandé de séparer méthodiquement plusieurs causes d'échec qui produisaient le même symptôme en surface (`AADSTS7000215`) - une contrainte de protocole (redirect_uri HTTPS/localhost), une confusion d'interface (Secret ID vs Secret Value), une erreur de contexte (mauvais realm), et enfin un secret réellement invalide, isolé par un test direct contre l'endpoint Microsoft plutôt que par des tentatives successives à travers Keycloak. C'est exactement ce type de diagnostic en couches - réseau, puis configuration, puis donnée elle-même - qui se transpose directement à un incident de SSO en production.

## Étapes à venir

- Suppression de l'administrateur Keycloak temporaire, `kcadmin` validé comme unique compte d'administration
- Protection d'une véritable application de test via le broker Keycloak (client OIDC confidentiel distinct de la console d'administration)
- Test délibéré d'une redirect_uri invalide et d'une validation de JWT laxiste, puis correctifs (PKCE, validation stricte d'audience et de signature)
- Mapping d'attributs (mappers) entre les revendications du jeton Entra ID et les attributs utilisateur Keycloak, pour éviter l'étape manuelle de revue de profil à chaque premier lien de compte
- Passage de `start-dev` à un mode durci (`start`, TLS, variables de secrets hors du `docker-compose.yml` en clair)
