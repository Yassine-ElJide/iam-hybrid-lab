# 05 - Keycloak SSO (federation OIDC avec Entra ID)

Statut : Keycloak deploye en conteneur sur `LINUX01`, realm dedie `lab_local_sso` cree, federation OIDC (brokering) avec le tenant Entra ID operationnelle de bout en bout - connexion testee avec succes via le compte Entra ID jusqu'a la console de compte Keycloak.

## Pourquoi ce module

Le socle AD (foret `lab.local`) et le module hybride (synchronisation vers Entra ID) couvrent l'identite d'annuaire. En entreprise, les applications elles-memes ne parlent presque jamais directement a l'annuaire : elles s'authentifient via un **Identity Provider (IdP) applicatif**, qui expose des protocoles standards (OIDC, SAML) et centralise le SSO vers un parc heterogene d'applications internes et SaaS. Keycloak est l'implementation open-source de reference de ce role, largement utilisee en entreprise la ou un IdP commercial (Okta, Auth0, Entra ID lui-meme en mode applicatif) n'est pas retenu.

Objectif de ce module : deployer Keycloak comme **broker** - c'est-a-dire un IdP qui ne gere pas lui-meme les mots de passe, mais delegue l'authentification a un IdP externe deja existant (ici, le tenant Entra ID du module 04) via le protocole OpenID Connect. C'est exactement le modele utilise quand une entreprise veut exposer une authentification unifiee a des applications tierces sans dupliquer ses comptes Entra ID dans chaque outil.

## Docker : installation sur LINUX01

Keycloak est distribue officiellement comme image conteneur (`quay.io/keycloak/keycloak`) - il n'existe pas d'installeur "classique" supporte pour une installation directement sur l'hote. Docker est donc un prerequis, pas un choix de confort.

### Pourquoi un conteneur plutot qu'une installation native

Un conteneur isole le processus Keycloak (et sa JVM Quarkus) du reste du systeme : pas de dependances Java a gerer manuellement sur l'hote, demarrage/arret/mise a jour reproductibles par une seule commande, et le meme `docker-compose.yml` peut etre rejoue a l'identique en cas de reinstallation. C'est aussi, tres concretement, la maniere dont Keycloak est deploye dans l'ecrasante majorite des environnements de production reels.

### Provisionnement de LINUX01

`LINUX01` est une VM Ubuntu Server 24.04 LTS dediee a ce role (distincte des DC et de WST-01). Installation standard via l'installeur Ubuntu Server (ici a l'etape de selection du modele de clavier) :

![Etape de selection du modele de clavier dans l'installeur Ubuntu Server](captures/installeur-ubuntu-selection-clavier.png)

Reseau ensuite configure en IP statique sur le reseau interne du lab :

![Configuration de l'interface reseau ens37 en IP statique dans le netplan de LINUX01](captures/linux01-netplan-config-ens37.png)

```bash
sudo netplan apply
```

![Avant/apres l'application du netplan : l'interface ens37 passe de link-local a 192.168.100.20/24](captures/linux01-netplan-avant-apres-apply.png)

Verification rapide de l'espace disque disponible avant d'y installer Docker et la pile Keycloak/PostgreSQL :

![Verification de l'espace disque disponible (df -h) et du partitionnement (lsblk) sur LINUX01](captures/linux01-disque-df-lsblk.png)

Premiere connexion SSH depuis le poste de travail, confirmant l'acces distant a la VM :

![Premiere connexion SSH a LINUX01 (ubuntu@192.168.78.133), banniere de bienvenue Ubuntu 24.04](captures/linux01-premiere-connexion-ssh.png)

Le service SSH n'etait pas actif par defaut sur l'image utilisee - verification et activation explicites avant de pouvoir s'y connecter depuis l'exterieur :

![Verification de l'etat du service SSH (inactive/dead) avant activation explicite](captures/linux01-ssh-status-avant-activation.png)

### Installation du moteur Docker

Suivant la procedure officielle Docker (depot APT dedie, plutot que le paquet `docker.io` d'Ubuntu, en retard de version) :

```bash
sudo apt install -y ca-certificates curl gnupg
```

![Installation des prerequis (ca-certificates, curl, gnupg) avant l'ajout du depot Docker officiel](captures/linux01-apt-install-prerequis-docker.png)

Puis ajout de la cle GPG et du depot officiel Docker, et installation de `docker-ce`, `docker-ce-cli`, `containerd.io` et du plugin `docker-compose-plugin`. Verification finale avec l'image de test officielle :

```bash
sudo docker run hello-world
```

![Sortie de "docker run hello-world" confirmant que l'installation Docker fonctionne correctement](captures/linux01-docker-hello-world.png)

## Inscription de l'application Entra ID (`keycloack-broker`)

Avant de configurer Keycloak, Entra ID doit connaitre Keycloak comme une application cliente autorisee a demander des jetons OIDC. Cela passe par une **inscription d'application** (App Registration) dans le meme tenant que celui cree et synchronise au module 04 (`yassineeljide12gmail.onmicrosoft.com`) :

![Vue d'ensemble du tenant Default Directory utilise, meme tenant que celui du module 04](captures/entra-tenant-default-directory-overview.png)

Un detail qui vaut la peine d'etre note : Entra ID propose deux chemins visuellement differents pour arriver au meme resultat - soit directement via **Inscriptions d'applications -> Nouvelle inscription**, soit via **Applications d'entreprise -> Creer votre propre application**, en choisissant l'option "Inscrire une application a integrer a Microsoft Entra ID" :

![Dialogue "Creer votre propre application" depuis la galerie Applications d'entreprise](captures/entra-creer-propre-application-dialog.png)

Les deux chemins convergent en realite vers le **meme objet sous-jacent** : une inscription d'application (avec son ID d'application et ID d'objet) qui apparait a la fois dans "Inscriptions d'applications" et, une fois consentie, comme principal de service dans "Applications d'entreprise". C'est une source frequente de confusion pour qui decouvre Entra ID - les deux blades ne sont que deux vues du meme objet, pas deux objets distincts.

Formulaire d'inscription rempli pour `keycloack-broker` (type de compte : comptable a un seul tenant) :

![Formulaire d'inscription de l'application keycloack-broker dans Entra ID](captures/entra-inscrire-application-keycloak-broker-form.png)

Vue d'ensemble de l'application d'entreprise une fois creee, avec son ID d'application (`149bf0d9-94ed-4cdc-a689-...`) et son ID d'objet :

![Vue d'ensemble de l'application d'entreprise keycloack-broker, avec ID d'application et ID d'objet](captures/entra-enterprise-app-vue-ensemble.png)

### Creation du secret client

Keycloak s'authentifiera aupres d'Entra ID avec un couple **Client ID / Client Secret** (flux "confidential client", adapte a un IdP serveur qui peut garder un secret, par opposition a une application mobile ou SPA qui ne le pourrait pas en toute securite).

Premiere tentative bloquee par un manque de permissions sur le compte utilise a ce moment-la :

![Panneau Certificats & secrets inaccessible, bandeau rouge signalant des permissions insuffisantes](captures/entra-secret-client-bloque-permissions-insuffisantes.png)

Une fois les permissions corrigees, creation du secret avec une description explicite et une duree d'expiration de 180 jours (volontairement courte - une bonne pratique a reproduire en entreprise plutot qu'un secret "jamais expirant") :

![Dialogue de creation d'un nouveau secret client, description keycloack-prod, expiration 180 jours](captures/entra-ajouter-secret-client-dialog.png)

Secret cree avec succes :

![Secret client keycloack-prod cree, valeur et ID de secret affiches (valeur masquee ici)](captures/entra-secret-client-cree-keycloak-prod.png)

**Piege classique documente ici volontairement** : Entra ID affiche cote a cote, dans le meme tableau, la **Valeur** du secret et son **ID de secret** - deux chaines qui se ressemblent superficiellement mais n'ont rien a voir. La Valeur est le secret a utiliser pour l'authentification OIDC ; l'ID de secret n'est qu'un identifiant de gestion (pour revoquer ou renouveler ce secret precis parmi plusieurs). Confondre les deux lors de la configuration de Keycloak a ete, concretement, l'une des causes de l'incident 3 ci-dessous.

## Deploiement de Keycloak + PostgreSQL via Docker Compose

Keycloak necessite une base de donnees pour stocker realms, utilisateurs, clients et configuration des IdP - PostgreSQL a ete choisi (option recommandee par la documentation officielle pour un usage au-dela d'un simple test H2 en memoire).

```bash
mkdir ~/keycloak-stack && cd ~/keycloak-stack
nano docker-compose.yml
docker compose up -d
```

Contenu du `docker-compose.yml` utilise (deux services, un reseau et un volume dedies) :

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

Note assumee : `start-dev` (mode developpement, sans TLS devant Keycloak) est utilise ici parce que le lab tourne en HTTP interne sans reverse proxy devant Keycloak - en production, Keycloak tourne derriere un reverse proxy TLS et en mode `start` (durci), jamais en `start-dev` expose directement.

```bash
docker compose logs -f keycloak
```

Telechargement des images (PostgreSQL 16 et Keycloak) en cours :

![Docker Compose en train de telecharger les images postgres et keycloak (7/21 etapes)](captures/linux01-docker-compose-up-pulling.png)

Puis demarrage complet des deux conteneurs :

![Docker Compose demarre les deux conteneurs (postgres, keycloak) avec succes](captures/linux01-docker-compose-up-termine.png)

Les logs du conteneur Keycloak confirment le demarrage et la creation d'un **administrateur temporaire** a partir des variables d'environnement :

![Logs de demarrage de Keycloak : creation d'un utilisateur admin temporaire, demarrage reussi en 21s](captures/keycloak-logs-bootstrap-admin-temporaire.png)

A noter dans ces memes logs : Keycloak signale explicitement que `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD` sont **deprecies** au profit de `KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD` - toujours fonctionnels dans cette version mais a migrer avant une prochaine montee de version majeure.

## Premiere connexion et creation d'un administrateur permanent

Connexion a la console Keycloak (`http://192.168.78.133:8080`) avec l'admin temporaire : un bandeau jaune rappelle explicitement qu'il s'agit d'un compte **temporaire**, a remplacer par un compte permanent avant toute utilisation durable.

![Console Keycloak du realm master, bandeau jaune signalant un administrateur temporaire](captures/keycloak-master-realm-admin-temporaire-banner.png)

Un utilisateur permanent `kcadmin` a ete cree dans le realm `master`, avec le role `admin` attribue explicitement via l'onglet Role mapping (plutot que de continuer a utiliser le compte temporaire, qui n'est pas concu pour un usage durable) :

![Utilisateur kcadmin, onglet Role mapping, role admin assigne](captures/keycloak-kcadmin-role-admin-assigne.png)

Premiere tentative de connexion avec ce nouveau compte rejetee (identifiants incorrects saisis lors du tout premier test) - corrige simplement en resaisissant les bons identifiants :

![Page de connexion Keycloak rejetant une premiere tentative de connexion avec kcadmin](captures/keycloak-login-page-invalid-credentials-kcadmin.png)

Suppression de l'administrateur temporaire prevue une fois `kcadmin` valide comme remplacement fonctionnel (voir Etapes a venir).

## Creation du realm `lab_local_sso`

Un **realm** Keycloak est un espace d'administration isole (utilisateurs, clients, IdP, politiques propres) - utiliser un realm dedie plutot que le realm `master` (reserve a l'administration de Keycloak lui-meme) est la pratique standard pour heberger la configuration applicative.

![Dialogue de creation de realm, nom lab_local_sso](captures/keycloak-create-realm-lab-local-sso-dialog.png)

![Notification de creation reussie, realm lab_local_sso visible dans la liste des realms geres](captures/keycloak-realm-lab-local-sso-cree.png)

## Configuration de l'Identity Provider OIDC vers Entra ID

Dans le realm `lab_local_sso`, ajout d'un fournisseur d'identite de type **OpenID Connect v1.0** parmi les options proposees par Keycloak :

![Liste des types de fournisseurs d'identite disponibles dans Keycloak (OpenID Connect v1.0, Microsoft, etc.)](captures/keycloak-identity-providers-liste-tuiles.png)

![Formulaire vierge d'ajout d'un fournisseur OpenID Connect, alias "oidc" par defaut](captures/keycloak-add-oidc-provider-formulaire-vide.png)

Une premiere ebauche de ce formulaire, ouverte alors que Keycloak etait encore joint via l'adresse IP directe de LINUX01 (avant la mise en place du tunnel SSH documentee a l'incident 1 ci-dessous) :

![Meme formulaire OIDC vierge, ouvert avant la correction de l'acces via IP directe](captures/keycloak-add-oidc-provider-mauvaise-ip-formulaire-vide.png)

Keycloak genere automatiquement une **Redirect URI** a renseigner cote Entra ID (`.../realms/lab_local_sso/broker/entra-id/endpoint`), et permet de renseigner un unique endpoint de decouverte OIDC plutot que de saisir manuellement chaque URL (autorisation, jeton, deconnexion, JWKS) :

```
https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration
```

Keycloak resout ce endpoint et pre-remplit automatiquement l'ensemble des URLs Microsoft correspondantes - cette capacite de decouverte automatique est l'un des interets concrets du standard OIDC par rapport a une configuration SAML, ou chaque URL doit generalement etre saisie ou importee via metadonnees XML separement.

![Formulaire OIDC rempli : alias entra-id, endpoint de decouverte valide (coche verte), Client ID renseigne](captures/keycloak-oidc-provider-entra-id-formulaire-rempli.png)

Creation reussie, avec les URLs Microsoft (autorisation, jeton, deconnexion, userinfo) deja renseignees automatiquement par la decouverte :

![Fournisseur OIDC entra-id cree avec succes, URLs Microsoft pre-remplies via la decouverte automatique](captures/keycloak-oidc-provider-entra-id-cree-succes.png)

## Incidents et diagnostics (saga de mise en service du broker)

Cette section documente, sans enjolivement, l'enchainement reel de pannes rencontrees avant d'obtenir une federation fonctionnelle - volontairement laisse en l'etat car c'est ce travail de diagnostic, plus que la configuration elle-meme, qui constitue l'essentiel de la valeur pedagogique de ce module.

### Incident 1 : redirect_uri refusee car ni HTTPS ni localhost

**Quoi.** Premiere tentative de test du broker : Entra ID refuse la redirection vers l'URI generee par Keycloak, qui pointait vers l'IP du lab (`http://192.168.78.133:8080/...`).

![Erreur Entra ID : l'URI de redirection doit commencer par HTTPS ou localhost](captures/entra-erreur-redirect-uri-https-localhost-requis.png)

**Comment.** Entra ID (comme la quasi-totalite des IdP OIDC modernes) interdit par defaut les redirect URI en HTTP brut sur une adresse IP ou un nom de domaine quelconque - seules les URI en `https://` ou en `http://localhost` (et variantes 127.0.0.1) sont acceptees sans configuration additionnelle, pour empecher qu'un jeton d'autorisation soit intercepte en clair sur le reseau.

**Detecter.** Message d'erreur explicite au moment de l'ajout de l'URI de redirection dans l'inscription d'application - pas besoin d'outillage specifique, Entra ID bloque la saisie elle-meme.

**Corriger.** Plutot que de mettre en place un certificat TLS pour un lab interne (disproportionne ici), un **tunnel SSH local** a ete etabli depuis le poste Windows vers LINUX01, pour que Keycloak soit joignable via `http://localhost:8080` du point de vue du navigateur qui effectue la redirection OIDC :

```powershell
ssh -L 8080:localhost:8080 ubuntu@192.168.78.133
```

![Tunnel SSH etabli depuis PowerShell, redirection du port local 8080 vers LINUX01](captures/windows-tunnel-ssh-powershell.png)

Une fois l'acces effectue via `http://localhost:8080` plutot que via l'IP directe, l'URI de redirection a pu etre acceptee par Entra ID.

A titre de reference, la page de connexion standard du realm `master` (ici accedee directement via l'IP de LINUX01, avant le passage par le tunnel) :

![Page de connexion Keycloak du realm master](captures/keycloak-login-page-master-realm.png)

![URI de redirection localhost acceptee par Entra ID apres mise en place du tunnel SSH](captures/entra-redirect-uri-localhost-configure.png)

En entreprise, ce probleme ne se pose pas de la meme maniere : Keycloak est systematiquement expose derriere un nom de domaine avec certificat TLS valide, rendant l'URI nativement conforme sans artifice de tunnel.

### Incident 2 : confusion repetee entre Secret ID et Secret Value

**Quoi.** Apres config du Client Secret dans Keycloak avec la valeur copiee depuis Entra ID, la federation echouait systematiquement des la premiere tentative de connexion, avec une erreur generique Keycloak cote navigateur :

![Erreur Keycloak generique "Unexpected error when authenticating with identity provider" lors de la premiere tentative](captures/keycloak-broker-error-unexpected-identity-provider.png)

**Comment.** Comme note plus haut, le tableau des secrets clients Entra ID affiche **Valeur** et **ID de secret** sur la meme ligne, avec un bouton de copie pour chacun - une copie du mauvais champ produit un secret syntaxiquement plausible (meme format de chaine) mais fonctionnellement invalide, sans qu'aucune erreur de saisie ne soit visible a l'oeil nu.

**Detecter.** Logs du conteneur Keycloak montrant un rejet repete de type `AADSTS7000215: Invalid client secret provided` lors de l'echange du code d'autorisation contre un jeton.

**Corriger.** Re-copie attentive, champ par champ, de la colonne **Valeur** (et non **ID de secret**) vers le champ Client Secret de Keycloak. Cet incident, plus que les autres, illustre pourquoi un diagnostic fiable passe par l'isolation de chaque variable (voir incident 4) plutot que par une nouvelle tentative "a l'aveugle".

### Incident 3 : mauvais realm utilise lors de la reconfiguration du fournisseur OIDC

**Quoi.** Apres suppression et recreation du fournisseur d'identite pour repartir d'une configuration propre, le bouton de connexion "entra-id" avait disparu de la page de connexion Keycloak.

![Page de connexion Keycloak : le bouton entra-id n'apparait plus apres la recreation](captures/keycloak-bouton-entra-id-visible-login-page.png)

**Comment.** Le fournisseur avait ete recree en etant, par inattention, toujours positionne sur le realm **`master`** au lieu de `lab_local_sso` - visible a posteriori dans l'URI de redirection generee, qui contenait `realms/master/broker/entra-id/endpoint` au lieu de `realms/lab_local_sso/...`.

![Details du fournisseur recree, redirect URI contenant par erreur realms/master au lieu de lab_local_sso](captures/keycloak-oidc-provider-mauvais-realm-master-redirect-uri.png)

**Detecter.** Comparaison directe de l'URI de redirection affichee par Keycloak avec celle attendue (et deja enregistree cote Entra ID) - une simple inspection visuelle a suffi une fois l'hypothese du bon realm envisagee.

**Corriger.** Suppression du fournisseur mal cree, puis recreation en verifiant explicitement, avant toute saisie, que le realm actif dans la console Keycloak etait bien `lab_local_sso`. Le bouton de connexion "entra-id" est reapparu immediatement sur la page de connexion du realm concerne.

Meme apres cette correction de realm, une nouvelle tentative de connexion a d'abord echoue avec la meme erreur generique - confirmant que le probleme de realm n'etait qu'une cause parmi plusieurs, et qu'une autre restait a isoler :

![Nouvelle erreur Keycloak apres correction du realm, signe qu'une seconde cause restait a diagnostiquer](captures/keycloak-broker-error-apres-echec-kcadmin.png)

### Incident 4 : secret toujours invalide - isolation par appel direct a l'endpoint token Microsoft

**Quoi.** Meme apres correction du realm, les logs continuaient a renvoyer la meme erreur `AADSTS7000215` sur un secret qui semblait pourtant correctement recopie.

**Comment.** A ce stade, deux hypotheses restaient en concurrence sans moyen simple de les departager en passant uniquement par Keycloak : soit le Client Secret restait mal recopie quelque part dans la chaine (console Keycloak, kcadm, UI), soit le secret genere cote Entra ID etait lui-meme corrompu ou expire des sa creation - deux causes radicalement differentes mais produisant exactement le meme symptome.

**Detecter.** Plutot que de continuer a modifier la configuration Keycloak par tatonnement, le secret a ete teste **independamment de Keycloak**, par un appel direct en `curl` a l'endpoint `/oauth2/v2.0/token` de Microsoft avec le flux `client_credentials` :

```bash
curl -X POST https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token \
  -d "client_id=<client-id>" \
  -d "scope=https://graph.microsoft.com/.default" \
  -d "client_secret=<client-secret>" \
  -d "grant_type=client_credentials"
```

Ce test isole une seule variable a la fois : si Microsoft refuse le secret dans cet appel minimal, hors de toute dependance a Keycloak, le probleme est garanti cote secret et non cote configuration du broker.

A noter au passage : un reflexe de vider le cache du navigateur entre deux tentatives a, une fois, fait reapparaitre la meme erreur apres qu'une correction semblait avoir fonctionne - rappel qu'il ne faut pas confondre une amelioration reelle avec un simple effet de cache navigateur masquant encore le vrai probleme sous-jacent :

![Erreur de federation reapparue apres un vidage de cache navigateur, illustrant un faux positif possible](captures/keycloak-broker-error-apres-cache-vide.png)

**Corriger.** Le premier test a echoue avec la meme erreur `AADSTS7000215`, confirmant que le secret lui-meme etait en cause. Un **nouveau secret** a ete genere depuis Entra ID, et - pour eliminer completement tout risque de transcription (copier-coller fautif, caractere perdu lors d'une lecture de capture d'ecran) - **tape directement dans le terminal par l'operateur**, plutot que relaye via une capture d'ecran. Le meme test `curl` a alors retourne un `access_token` valide, confirmant que le nouveau secret fonctionnait independamment de Keycloak. Ce secret valide a ensuite ete applique au fournisseur d'identite Keycloak via la CLI d'administration `kcadm.sh`, pour plus de fiabilite qu'une saisie dans l'interface web :

```bash
docker exec -it keycloak-stack-keycloak-1 /opt/keycloak/bin/kcadm.sh config credentials \
  --server http://localhost:8080 --realm master --user admin --password changeme

docker exec -it keycloak-stack-keycloak-1 /opt/keycloak/bin/kcadm.sh get identity-provider/instances -r lab_local_sso
```

![Sortie de kcadm.sh listant les fournisseurs d'identite configures dans le realm lab_local_sso](captures/linux01-kcadm-get-identity-provider-instances.png)

```bash
docker exec -it keycloak-stack-keycloak-1 /opt/keycloak/bin/kcadm.sh update identity-provider/instances/entra-id \
  -r lab_local_sso -s 'config.clientSecret=<nouveau-secret>'
```

![Mise a jour du client secret du fournisseur entra-id via kcadm.sh](captures/linux01-kcadm-update-client-secret.png)

### Connexion reussie

Apres cette derniere correction, la connexion via le bouton "entra-id" a pu etre menee a son terme : ecran de consentement Microsoft (autorisations demandees par l'application `keycloack-broker`) :

![Ecran de consentement Microsoft listant les autorisations demandees par keycloack-broker](captures/microsoft-consentement-autorisations-demandees.png)

Puis passage par l'ecran d'authentification sans mot de passe propose par defaut (passkey) :

![Ecran Microsoft proposant une authentification sans mot de passe (passkey) apres le consentement](captures/microsoft-ecran-passkey-post-authentification.png)

Et formulaire de revue du profil propose par Keycloak lors de ce tout premier lien entre le compte Entra ID et un compte local Keycloak (first broker login) :

![Formulaire Keycloak de revue des informations de profil lors du tout premier lien de compte (first broker login)](captures/keycloak-first-broker-login-review-profile.png)

Arrivee finale sur la **console de compte Keycloak**, connecte en tant qu'utilisateur Entra ID federe ("admin lab") plutot qu'en tant que compte Keycloak local - preuve que la federation OIDC fonctionne de bout en bout :

![Console de compte Keycloak atteinte avec succes, utilisateur connecte via le broker Entra ID (admin lab)](captures/keycloak-account-console-connexion-broker-reussie.png)

## Bilan

Comme le module Entra hybride, ce module a ete domine par le diagnostic plus que par la configuration elle-meme : la mise en place du fournisseur OIDC en soi tient en quelques champs, mais atteindre une federation reellement fonctionnelle a demande de separer methodiquement plusieurs causes d'echec qui produisaient le meme symptome en surface (`AADSTS7000215`) - une contrainte de protocole (redirect_uri HTTPS/localhost), une confusion d'interface (Secret ID vs Secret Value), une erreur de contexte (mauvais realm), et enfin un secret reellement invalide, isole par un test direct contre l'endpoint Microsoft plutot que par des tentatives successives a travers Keycloak. C'est exactement ce type de diagnostic en couches - reseau, puis configuration, puis donnee elle-meme - qui se transpose directement a un incident de SSO en production.

## Etapes a venir

- Suppression de l'administrateur Keycloak temporaire, `kcadmin` valide comme unique compte d'administration
- Protection d'une veritable application de test via le broker Keycloak (client OIDC confidentiel distinct de la console d'administration)
- Test delibere d'une redirect_uri invalide et d'une validation de JWT laxiste, puis correctifs (PKCE, validation stricte d'audience et de signature)
- Mapping d'attributs (mappers) entre les revendications du jeton Entra ID et les attributs utilisateur Keycloak, pour eviter l'etape manuelle de revue de profil a chaque premier lien de compte
- Passage de `start-dev` a un mode durci (`start`, TLS, variables de secrets hors du `docker-compose.yml` en clair)
