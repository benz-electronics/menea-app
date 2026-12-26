# Menea avec ton propre serveur

Menea peut déposer ses sauvegardes sur n'importe quel serveur WebDAV que tu gères toi-même. Les fichiers (`.mybody`, quelques centaines de Ko chacun) sont **chiffrés sur l'iPhone** avant d'être envoyés. Le serveur ne voit que la taille, l'heure et le nom du fichier (date et identifiant d'appareil aléatoire), ainsi que l'identifiant de ton code de récupération (ses 4 premiers caractères).

Menea conserve pour chaque appareil 7 sauvegardes quotidiennes et 6 sauvegardes mensuelles.

## Quelle solution te convient ?

| Tu as ... | Choisis |
|---|---|
| Nextcloud | [Nextcloud](#nextcloud), sans Docker |
| un NAS | [NAS](#nas-synology-qnap-et-autres), sans Docker |
| un serveur et un domaine, ports 80 et 443 accessibles | [Docker avec ton propre domaine](#docker-avec-ton-propre-domaine) |
| un serveur à la maison qui ne doit pas être exposé à Internet | [Uniquement à la maison](#uniquement-à-la-maison--tailscale-ou-lan) |
| un domaine chez Cloudflare, mais aucun port ouvert | [Cloudflare Tunnel](#cloudflare-tunnel) |

## Ce que le serveur doit savoir faire

- **HTTPS** avec un certificat auquel iOS fait confiance. Un certificat auto-signé ne fonctionne que si ta CA est installée sur l'iPhone et marquée comme fiable.
- Connexion avec nom d'utilisateur et mot de passe (Basic ou Digest)
- Les méthodes `MKCOL`, `PROPFIND` (Depth 0 et 1), `PUT`, `GET`, `DELETE`
- **Aucune redirection** : Menea ne les suit pas. Une page de connexion placée devant (p. ex. Cloudflare Access, Authelia) bloque l'app.

## Saisir le serveur dans Menea

**Réglages › Export et sauvegarde › Stockage personnel › Serveur personnel**

- **Adresse**, p. ex. `https://menea.example.com/`
- **Nom d'utilisateur** et **mot de passe**

Menea y crée le dossier `Menea`. Si l'adresse se termine déjà par `Menea`, c'est ce dossier qui est utilisé.

## Docker : préparation

Valable pour les trois solutions avec Docker. Tu as besoin de Docker avec Compose. Les commandes sont prévues pour Linux.

1. Copie ce dossier sur ton serveur et place-toi dedans.
2. Crée les dossiers et la configuration :

   ```sh
   mkdir -p data auth
   cp .env.example .env
   chmod 600 .env
   id -u; id -g
   ```

   Inscris les deux nombres dans `.env`, à `PUID` et `PGID`. Fais-le en tant qu'utilisateur normal, pas en tant que root.
3. Crée l'utilisateur `menea`. Le mot de passe te sera demandé ; choisis-en un long et aléatoire :

   ```sh
   docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD/auth:/auth" \
     httpd:2.4-alpine htpasswd -cB /auth/users.htpasswd menea
   chmod 600 auth/users.htpasswd
   ```

   `-c` recrée entièrement le fichier. Ne mets pas cette option si, plus tard, tu ajoutes d'autres utilisateurs ou changes un mot de passe. Tous les utilisateurs voient les mêmes fichiers.

Sans le fichier `auth/users.htpasswd`, le serveur WebDAV ne démarre pas correctement. Commence donc par cette étape.

## Docker avec ton propre domaine

Caddy obtient et renouvelle le certificat automatiquement.

1. Fais pointer l'entrée DNS de ton domaine (A, et aussi AAAA en IPv6) vers ton serveur.
2. Rends les ports **80 et 443** accessibles (pare-feu et, à la maison, redirection de ports dans le routeur).
3. Définis dans `.env` :

   ```
   COMPOSE_PROFILES=domain
   MENEA_DOMAIN=menea.example.com
   ```
4. Démarre et regarde le journal :

   ```sh
   docker compose up -d
   docker compose logs -f
   ```
5. [Teste le serveur](#tester-le-serveur) et saisis `https://menea.example.com/` dans Menea.

## Uniquement à la maison : Tailscale ou LAN

### Tailscale (recommandé)

Ton serveur n'est accessible qu'à tes propres appareils, même en déplacement, et dispose malgré tout d'un certificat valable.

1. Installe Tailscale sur le serveur et sur l'iPhone, avec le même tailnet.
2. Dans l'administration de Tailscale, sous **DNS**, active MagicDNS et **HTTPS Certificates**. Le nom de l'appareil apparaît alors dans un registre public de certificats ; choisis donc un nom neutre.
3. Laisse le profil vide dans `.env` : `COMPOSE_PROFILES=`
4. Démarre :

   ```sh
   docker compose up -d
   sudo tailscale serve --bg 8080
   tailscale serve status
   ```
5. Saisis dans Menea l'adresse affichée, p. ex. `https://server.tailnet-name.ts.net/`.

Tailscale doit être connecté sur l'iPhone quand Menea fait une sauvegarde. Utilise `serve`, pas `funnel` : Funnel rend le serveur public.

### LAN uniquement, avec ta propre CA

Pour les personnes expérimentées. Il te faut un nom que ton routeur ou ton DNS local associe au serveur, p. ex. `menea.home.arpa`.

1. Définis dans `.env` `COMPOSE_PROFILES=domain` et `MENEA_DOMAIN=menea.home.arpa`.
2. Dans `caddy/Caddyfile`, supprime le `#` devant `tls internal`.
3. Démarre et récupère le certificat de la CA :

   ```sh
   docker compose up -d
   docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./root.crt
   ```
4. Envoie `root.crt` sur ton iPhone (p. ex. avec AirDrop) et installe le profil sous **Réglages › Général › VPN et gestion de l'appareil**.
5. Active-le sous **Réglages › Général › Informations › Réglages des certificats**.

Ton iPhone fait ensuite confiance à tous les certificats de cette CA. Ne transmets jamais le dossier `/data` de Caddy : il contient la clé privée de la CA.

## Cloudflare Tunnel

Aucun port ouvert, pas de Caddy. Tu as besoin d'un domaine géré chez Cloudflare.

**Bon à savoir :** la connexion TLS se termine chez Cloudflare. Cloudflare pourrait donc voir ton identifiant WebDAV et ton mot de passe ainsi que les fichiers chiffrés, mais pas leur contenu. Si tu ne le souhaites pas, choisis Tailscale ou ton propre domaine avec Caddy.

1. Dans le tableau de bord de Cloudflare, ouvre **Networking › Tunnels** et crée un tunnel.
2. Dans la commande d'installation affichée, copie uniquement le token et définis dans `.env` :

   ```
   COMPOSE_PROFILES=tunnel
   TUNNEL_TOKEN=ton-token
   ```
3. Démarre avec `docker compose up -d`.
4. Dans le tunnel, sous **Routes**, ajoute une **Published application** :
   - Hostname : `menea.example.com`
   - Service URL : `http://webdav:8080`
5. [Teste le serveur](#tester-le-serveur) et saisis `https://menea.example.com/` dans Menea.

- **Pas de Cloudflare Access devant :** la page de connexion bloque Menea. Si le nom est déjà derrière Access, il lui faut une règle Bypass. Seul le mot de passe WebDAV assure alors encore la protection.
- La protection contre les bots et les challenges peuvent aussi bloquer l'app. Exclus-en le nom d'hôte.
- La limite d'envoi de Cloudflare (100 Mo par requête avec l'offre gratuite) n'a pas d'importance ; les sauvegardes sont bien plus petites.

## Nextcloud

1. Dans Nextcloud, crée un **mot de passe d'application** pour Menea sous **Paramètres › Sécurité**.
2. Saisis dans Menea :
   - Adresse : `https://cloud.example.com/remote.php/dav/files/USERNAME/`
   - Nom d'utilisateur : ton utilisateur Nextcloud
   - Mot de passe : le mot de passe d'application

Remplace `USERNAME` par ton nom d'utilisateur. L'adresse exacte se trouve dans l'app Fichiers, en bas à gauche dans les paramètres. Si Nextcloud est installé dans un sous-dossier, celui-ci fait partie de l'adresse : `https://example.com/nextcloud/remote.php/...`

## NAS (Synology, QNAP et autres)

Les noms des menus varient selon la version.

1. Active WebDAV **via HTTPS** et laisse HTTP désactivé.
   - **Synology :** installe le paquet **WebDAV Server** et active HTTPS (port 5006 par défaut).
   - **QNAP :** **Panneau de configuration › Services réseau et de fichiers › Win/Mac/NFS/WebDAV › WebDAV**.
2. Crée un utilisateur dédié et un dossier partagé. L'utilisateur ne doit pouvoir lire et écrire que dans ce dossier.
3. Configure un certificat valable pour le nom de ton NAS, p. ex. de Let's Encrypt. Avec ce certificat, l'adresse IP ne fonctionne pas.
4. Saisis l'adresse **avec le dossier partagé**, p. ex. `https://nas.example.com:5006/backup/`. Au niveau supérieur, Menea ne peut généralement pas créer de dossier.

Si possible, n'expose pas directement le NAS à Internet ; utilise plutôt un VPN comme Tailscale.

## Tester le serveur

Remplace l'adresse et l'utilisateur. `curl` demande le mot de passe à chaque fois.

```sh
URL=https://menea.example.com
curl -i -u menea -X PROPFIND -H "Depth: 0" "$URL/"
```

La bonne réponse est **207**. Pour le test complet avec écriture et suppression :

```sh
echo test > test.txt
curl -i -u menea -X MKCOL "$URL/Test/"
curl -i -u menea -T test.txt "$URL/Test/test.txt"
curl -i -u menea "$URL/Test/test.txt"
curl -i -u menea -X DELETE "$URL/Test/"
```

Réponses attendues : 201, 201, 200 et 204. Pour une connexion Digest, ajoute `--digest`. N'utilise pas `-k` : cette option masquerait des erreurs de certificat qui font échouer Menea.

## Si ça ne marche pas

| Problème | Cause et solution |
|---|---|
| 401 | Nom d'utilisateur ou mot de passe incorrect. Avec Nextcloud, prends le mot de passe d'application. |
| 301, 302, 307, 308 | Redirection. Saisis directement l'adresse de destination, avec `https://`, ou retire la page de connexion placée devant. |
| 403 | Aucun droit dans le dossier, ou une protection (p. ex. de Cloudflare) bloque l'accès. |
| 404 ou 409 | Adresse incorrecte ou dossier parent manquant. |
| 405 | Aucun WebDAV ne fonctionne à cette adresse. Avec `MKCOL` : le dossier existe déjà. |
| La lecture marche, pas l'écriture (404, 405 ou 5xx) | Souvent, les droits d'écriture manquent : `PUID` et `PGID` doivent correspondre au propriétaire de `data`. Sinon, vérifie l'espace de stockage. |
| 502 | Le serveur WebDAV ne fonctionne pas : `docker compose logs webdav` |
| Erreur de certificat | Le nom ne correspond pas, le certificat a expiré ou l'iPhone ne fait pas confiance à la CA. |
| Caddy n'obtient pas de certificat | Le DNS ne pointe pas vers le serveur ou le port 80/443 est fermé : `docker compose logs caddy` |
| Pas de connexion | Tailscale est-il connecté sur l'iPhone ? En LAN : est-ce le même Wi-Fi, et Menea a-t-elle le droit d'accéder au réseau local ? |

## Mettre à jour

Les versions sont fixées dans `docker-compose.yml`. Regarde de temps en temps s'il y en a de nouvelles, en particulier des mises à jour de sécurité : [rclone](https://github.com/rclone/rclone/releases), [Caddy](https://github.com/caddyserver/caddy/releases), [cloudflared](https://github.com/cloudflare/cloudflared/releases). Inscris le nouveau numéro et exécute :

```sh
docker compose pull
docker compose up -d
```

Tes sauvegardes dans `data` sont conservées.

## Sécurité

- **Personne ne peut retrouver ton code de récupération ni ton mot de passe de sauvegarde**, pas même le développeur. Sans eux, les sauvegardes sont inutilisables. Conserve-les séparément de l'iPhone et du serveur.
- **Un utilisateur dédié à Menea**, avec son propre mot de passe, long, et un accès limité à ce dossier.
- **Sauvegarde aussi le serveur.** Copie régulièrement `data` à un autre endroit. Les fichiers sont déjà chiffrés.
- Une personne qui connaît les identifiants WebDAV ne peut pas lire les sauvegardes, mais elle peut les **supprimer**.
- Ne modifie pas `127.0.0.1:8080` dans `docker-compose.yml`. Ce port n'est pas chiffré.
- `.env` et `auth/` contiennent des données d'accès. Ne les mets en ligne nulle part.
