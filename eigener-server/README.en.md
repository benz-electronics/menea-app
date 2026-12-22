# Menea with your own server

Menea can store its backups on any WebDAV server you run yourself. The files (`.mybody`, a few 100 KB each) are **encrypted on the iPhone** before they are uploaded. The server only sees size, time and file name (date and a random device ID), plus the identifier of your recovery code (its first 4 characters).

Menea keeps 7 daily and 6 monthly backups per device.

## Which way suits you?

| You have ... | Use |
|---|---|
| Nextcloud | [Nextcloud](#nextcloud), no Docker needed |
| a NAS | [NAS](#nas-synology-qnap-and-others), no Docker needed |
| a server and a domain, ports 80 and 443 reachable | [Docker with your own domain](#docker-with-your-own-domain) |
| a server at home that should stay off the internet | [At home only](#at-home-only-tailscale-or-lan) |
| a domain at Cloudflare, but no open ports | [Cloudflare Tunnel](#cloudflare-tunnel) |

## What the server must support

- **HTTPS** with a certificate iOS trusts. Self-signed only works if your CA is installed and trusted on the iPhone.
- Login with user name and password (Basic or Digest)
- The methods `MKCOL`, `PROPFIND` (Depth 0 and 1), `PUT`, `GET`, `DELETE`
- **No redirects**: Menea does not follow them. A login page in front (such as Cloudflare Access or Authelia) blocks the app.

## Set it up in Menea

**Settings › Export & Backup › Own Storage › Own Server**

- **Address**, e.g. `https://menea.example.com/`
- **User name** and **password**

Menea creates the folder `Menea` there. If the address already ends in `Menea`, that folder is used.

## Docker: preparation

Applies to all three Docker options. You need Docker with Compose. The commands are written for Linux.

1. Copy this folder to your server and change into it.
2. Create the folders and the configuration:

   ```sh
   mkdir -p data auth
   cp .env.example .env
   chmod 600 .env
   id -u; id -g
   ```

   Enter the two numbers in `.env` as `PUID` and `PGID`. Do this as a normal user, not as root.
3. Create the user `menea`. You are asked for the password; use a long random one:

   ```sh
   docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD/auth:/auth" \
     httpd:2.4-alpine htpasswd -cB /auth/users.htpasswd menea
   chmod 600 auth/users.htpasswd
   ```

   `-c` creates the file from scratch. Leave it out when you add more users or change a password later. All users see the same files.

The WebDAV server does not start properly without `auth/users.htpasswd`, so do this step first.

## Docker with your own domain

Caddy obtains and renews the certificate automatically.

1. Point the DNS record of your domain (A, with IPv6 also AAAA) to your server.
2. Make ports **80 and 443** reachable (firewall; at home, port forwarding in the router).
3. Set in `.env`:

   ```
   COMPOSE_PROFILES=domain
   MENEA_DOMAIN=menea.example.com
   ```
4. Start it and watch the log:

   ```sh
   docker compose up -d
   docker compose logs -f
   ```
5. [Test the server](#test-the-server) and enter `https://menea.example.com/` in Menea.

## At home only: Tailscale or LAN

### Tailscale (recommended)

Your server is reachable only from your own devices, also when you are out, and still has a valid certificate.

1. Install Tailscale on the server and the iPhone, in the same tailnet.
2. In the Tailscale admin console under **DNS**, turn on MagicDNS and **HTTPS Certificates**. This publishes the device name in a public certificate log, so choose a neutral name.
3. Leave the profile empty in `.env`: `COMPOSE_PROFILES=`
4. Start it:

   ```sh
   docker compose up -d
   sudo tailscale serve --bg 8080
   tailscale serve status
   ```
5. Enter the address shown in Menea, e.g. `https://server.tailnet-name.ts.net/`.

Tailscale must be connected on the iPhone when Menea backs up. Use `serve`, not `funnel`: Funnel makes the server public.

### LAN only with your own CA

For advanced users. You need a name that your router or local DNS resolves to the server, e.g. `menea.home.arpa`.

1. Set `COMPOSE_PROFILES=domain` and `MENEA_DOMAIN=menea.home.arpa` in `.env`.
2. In `caddy/Caddyfile`, remove the `#` in front of `tls internal`.
3. Start it and copy out the CA certificate:

   ```sh
   docker compose up -d
   docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./root.crt
   ```
4. Send `root.crt` to your iPhone (e.g. with AirDrop) and install the profile under **Settings › General › VPN & Device Management**.
5. Turn it on under **Settings › General › About › Certificate Trust Settings**.

Your iPhone then trusts every certificate from this CA. Never share Caddy's `/data` folder; it contains the CA's private key.

## Cloudflare Tunnel

No open ports, no Caddy. You need a domain managed at Cloudflare.

**Good to know:** Cloudflare terminates the TLS connection. It could therefore see your WebDAV login and the encrypted files, but not their contents. If you don't want that, use Tailscale or your own domain with Caddy.

1. In the Cloudflare dashboard, open **Networking › Tunnels** and create a tunnel.
2. Copy only the token from the install command shown and set in `.env`:

   ```
   COMPOSE_PROFILES=tunnel
   TUNNEL_TOKEN=your-token
   ```
3. Start it with `docker compose up -d`.
4. In the tunnel, under **Routes**, add a **Published application**:
   - Hostname: `menea.example.com`
   - Service URL: `http://webdav:8080`
5. [Test the server](#test-the-server) and enter `https://menea.example.com/` in Menea.

- **No Cloudflare Access in front:** its login page blocks Menea. If the name is already behind Access, it needs a Bypass policy. Then only the WebDAV password protects it.
- Bot protection and challenges can block the app too. Exclude the hostname from them.
- Cloudflare's upload limit (100 MB per request on the free plan) doesn't matter; backups are much smaller.

## Nextcloud

1. In Nextcloud under **Settings › Security**, create an **app password** for Menea.
2. Enter in Menea:
   - Address: `https://cloud.example.com/remote.php/dav/files/USERNAME/`
   - User name: your Nextcloud user
   - Password: the app password

Replace `USERNAME` with your user name. The exact address is shown in the Files app, in the settings at the bottom left. If Nextcloud runs in a subfolder, include it: `https://example.com/nextcloud/remote.php/...`

## NAS (Synology, QNAP and others)

Menu names differ between versions.

1. Turn on WebDAV **over HTTPS** and leave HTTP off.
   - **Synology:** install the **WebDAV Server** package and enable HTTPS (default port 5006).
   - **QNAP:** **Control Panel › Network & File Services › Win/MAC/NFS/WebDAV › WebDAV**.
2. Create a separate user and a shared folder. The user may read and write only there.
3. Set up a valid certificate for your NAS's name, e.g. from Let's Encrypt. The IP address won't work with it.
4. Enter the address **including the shared folder**, e.g. `https://nas.example.com:5006/backup/`. Menea usually can't create a folder at the top level.

If possible, don't expose the NAS directly to the internet; use a VPN such as Tailscale.

## Test the server

Replace the address and user. `curl` asks for the password each time.

```sh
URL=https://menea.example.com
curl -i -u menea -X PROPFIND -H "Depth: 0" "$URL/"
```

The right answer is **207**. For the full test with writing and deleting:

```sh
echo test > test.txt
curl -i -u menea -X MKCOL "$URL/Test/"
curl -i -u menea -T test.txt "$URL/Test/test.txt"
curl -i -u menea "$URL/Test/test.txt"
curl -i -u menea -X DELETE "$URL/Test/"
```

Expected: 201, 201, 200 and 204. For Digest login, add `--digest`. Don't use `-k`: it would hide certificate errors that make Menea fail.

## If it doesn't work

| Problem | Cause and solution |
|---|---|
| 401 | Wrong user name or password. With Nextcloud, use the app password. |
| 301, 302, 307, 308 | Redirect. Enter the target address directly, with `https://`, or remove the login page in front. |
| 403 | No permission for the folder, or a protection (e.g. Cloudflare's) is blocking. |
| 404 or 409 | Wrong address or missing parent folder. |
| 405 | No WebDAV at this address. With `MKCOL`: the folder already exists. |
| Reading works, writing doesn't (404, 405 or 5xx) | Often missing write permission: `PUID` and `PGID` must match the owner of `data`. Otherwise check disk space. |
| 502 | The WebDAV server isn't running: `docker compose logs webdav` |
| Certificate error | Wrong name, expired certificate, or CA not trusted on the iPhone. |
| Caddy gets no certificate | DNS doesn't point to the server or port 80/443 is closed: `docker compose logs caddy` |
| No connection | Is Tailscale connected on the iPhone? On a LAN: same Wi-Fi, and is Menea allowed to access the local network? |

## Updating

The versions are pinned in `docker-compose.yml`. Check for new ones now and then, especially security updates: [rclone](https://github.com/rclone/rclone/releases), [Caddy](https://github.com/caddyserver/caddy/releases), [cloudflared](https://github.com/cloudflare/cloudflared/releases). Enter the new number and run:

```sh
docker compose pull
docker compose up -d
```

Your backups in `data` are kept.

## Security

- **Nobody can recover your recovery code or backup password**, not even the developer. Without them the backups are useless. Keep them separate from the iPhone and the server.
- **A separate user for Menea**, with its own long password and access to this folder only.
- **Back up the server too.** Copy `data` to another place regularly. The files are already encrypted.
- Anyone who knows the WebDAV login can't read the backups, but can **delete** them.
- Don't change `127.0.0.1:8080` in `docker-compose.yml`. That port is unencrypted.
- `.env` and `auth/` contain credentials. Don't upload them anywhere.
