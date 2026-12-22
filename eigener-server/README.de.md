# Menea mit eigenem Server

Menea kann seine Backups auf jedem WebDAV-Server ablegen, den du selbst betreibst. Die Dateien (`.mybody`, je einige 100 KB) werden **auf dem iPhone verschlüsselt**, bevor sie hochgeladen werden. Der Server sieht nur Grösse, Zeitpunkt und Dateiname (Datum und eine zufällige Geräte-ID) sowie die Kennung deines Wiederherstellungscodes (seine ersten 4 Zeichen).

Menea behält pro Gerät 7 tägliche und 6 monatliche Backups.

## Welcher Weg passt zu dir?

| Du hast ... | Nimm |
|---|---|
| Nextcloud | [Nextcloud](#nextcloud), kein Docker nötig |
| ein NAS | [NAS](#nas-synology-qnap-und-andere), kein Docker nötig |
| einen Server und eine Domain, Ports 80 und 443 erreichbar | [Docker mit eigener Domain](#docker-mit-eigener-domain) |
| einen Server zu Hause, der nicht ins Internet soll | [Nur zu Hause](#nur-zu-hause-tailscale-oder-lan) |
| eine Domain bei Cloudflare, aber keine offenen Ports | [Cloudflare Tunnel](#cloudflare-tunnel) |

## Was der Server können muss

- **HTTPS** mit einem Zertifikat, dem iOS vertraut. Selbst signiert geht nur, wenn deine CA auf dem iPhone installiert und als vertrauenswürdig markiert ist.
- Anmeldung mit Benutzername und Passwort (Basic oder Digest)
- Die Methoden `MKCOL`, `PROPFIND` (Depth 0 und 1), `PUT`, `GET`, `DELETE`
- **Keine Weiterleitungen**: Menea folgt ihnen nicht. Eine Login-Seite davor (z. B. Cloudflare Access, Authelia) blockiert die App.

## In Menea eintragen

**Einstellungen › Export & Backup › Eigener Speicherort › Eigener Server**

- **Adresse**, z. B. `https://menea.example.com/`
- **Benutzername** und **Passwort**

Menea legt dort den Ordner `Menea` an. Endet die Adresse schon auf `Menea`, wird dieser Ordner benutzt.

## Docker: Vorbereitung

Gilt für alle drei Docker-Wege. Du brauchst Docker mit Compose. Die Befehle sind für Linux gedacht.

1. Kopiere diesen Ordner auf deinen Server und wechsle hinein.
2. Lege Ordner und Konfiguration an:

   ```sh
   mkdir -p data auth
   cp .env.example .env
   chmod 600 .env
   id -u; id -g
   ```

   Trage die beiden Zahlen in `.env` bei `PUID` und `PGID` ein. Arbeite dabei als normaler Benutzer, nicht als root.
3. Lege den Benutzer `menea` an. Das Passwort wird abgefragt; nimm ein langes, zufälliges:

   ```sh
   docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD/auth:/auth" \
     httpd:2.4-alpine htpasswd -cB /auth/users.htpasswd menea
   chmod 600 auth/users.htpasswd
   ```

   `-c` erstellt die Datei neu. Lass es weg, wenn du später weitere Benutzer hinzufügst oder ein Passwort änderst. Alle Benutzer sehen dieselben Dateien.

Ohne die Datei `auth/users.htpasswd` startet der WebDAV-Server nicht richtig. Mach also zuerst diesen Schritt.

## Docker mit eigener Domain

Caddy holt und erneuert das Zertifikat automatisch.

1. Lass den DNS-Eintrag deiner Domain (A, bei IPv6 auch AAAA) auf deinen Server zeigen.
2. Mach die Ports **80 und 443** erreichbar (Firewall, zu Hause Portweiterleitung im Router).
3. Setze in `.env`:

   ```
   COMPOSE_PROFILES=domain
   MENEA_DOMAIN=menea.example.com
   ```
4. Starte und schau ins Log:

   ```sh
   docker compose up -d
   docker compose logs -f
   ```
5. [Teste den Server](#server-testen) und trage `https://menea.example.com/` in Menea ein.

## Nur zu Hause: Tailscale oder LAN

### Tailscale (empfohlen)

Dein Server ist nur für deine eigenen Geräte erreichbar, auch unterwegs, und hat trotzdem ein gültiges Zertifikat.

1. Installiere Tailscale auf Server und iPhone, mit demselben Tailnet.
2. Schalte in der Tailscale-Verwaltung unter **DNS** MagicDNS und **HTTPS Certificates** ein. Der Gerätename erscheint dadurch in einem öffentlichen Zertifikatsverzeichnis; wähle also einen neutralen Namen.
3. Lass in `.env` das Profil leer: `COMPOSE_PROFILES=`
4. Starte:

   ```sh
   docker compose up -d
   sudo tailscale serve --bg 8080
   tailscale serve status
   ```
5. Trage die angezeigte Adresse in Menea ein, z. B. `https://server.tailnet-name.ts.net/`.

Tailscale muss auf dem iPhone verbunden sein, wenn Menea sichert. Benutze `serve`, nicht `funnel`: Funnel macht den Server öffentlich.

### Nur LAN mit eigener CA

Für Fortgeschrittene. Du brauchst einen Namen, den dein Router oder lokaler DNS auf den Server auflöst, z. B. `menea.home.arpa`.

1. Setze in `.env` `COMPOSE_PROFILES=domain` und `MENEA_DOMAIN=menea.home.arpa`.
2. Entferne in `caddy/Caddyfile` das `#` vor `tls internal`.
3. Starte und kopiere das CA-Zertifikat heraus:

   ```sh
   docker compose up -d
   docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./root.crt
   ```
4. Schick `root.crt` auf dein iPhone (z. B. mit AirDrop) und installiere das Profil unter **Einstellungen › Allgemein › VPN & Geräteverwaltung**.
5. Schalte es unter **Einstellungen › Allgemein › Info › Zertifikatsvertrauenseinstellungen** ein.

Dein iPhone vertraut danach jedem Zertifikat dieser CA. Gib den Ordner `/data` von Caddy nie weiter; dort liegt ihr privater Schlüssel.

## Cloudflare Tunnel

Keine offenen Ports, kein Caddy. Du brauchst eine Domain, die bei Cloudflare verwaltet wird.

**Gut zu wissen:** Cloudflare beendet die TLS-Verbindung. Cloudflare könnte also dein WebDAV-Login und die verschlüsselten Dateien sehen, aber nicht deren Inhalt. Wenn du das nicht willst, nimm Tailscale oder die eigene Domain mit Caddy.

1. Öffne im Cloudflare-Dashboard **Networking › Tunnels** und erstelle einen Tunnel.
2. Kopiere aus dem angezeigten Installationsbefehl nur den Token und setze in `.env`:

   ```
   COMPOSE_PROFILES=tunnel
   TUNNEL_TOKEN=dein-token
   ```
3. Starte mit `docker compose up -d`.
4. Füge im Tunnel unter **Routes** eine **Published application** hinzu:
   - Hostname: `menea.example.com`
   - Service URL: `http://webdav:8080`
5. [Teste den Server](#server-testen) und trage `https://menea.example.com/` in Menea ein.

- **Kein Cloudflare Access davor:** Die Login-Seite blockiert Menea. Liegt der Name schon hinter Access, braucht er eine Bypass-Regel. Dann schützt nur noch das WebDAV-Passwort.
- Auch Bot-Schutz und Challenges können die App blockieren. Nimm den Hostnamen davon aus.
- Das Upload-Limit von Cloudflare (100 MB pro Anfrage im Gratis-Plan) spielt keine Rolle; Backups sind viel kleiner.

## Nextcloud

1. Erstelle in Nextcloud unter **Einstellungen › Sicherheit** ein **App-Passwort** für Menea.
2. Trage in Menea ein:
   - Adresse: `https://cloud.example.com/remote.php/dav/files/USERNAME/`
   - Benutzername: dein Nextcloud-Benutzer
   - Passwort: das App-Passwort

`USERNAME` ersetzt du durch deinen Benutzernamen. Die genaue Adresse steht in der Dateien-App unten links bei den Einstellungen. Liegt Nextcloud in einem Unterordner, gehört er dazu: `https://example.com/nextcloud/remote.php/...`

## NAS (Synology, QNAP und andere)

Die Menünamen unterscheiden sich je nach Version.

1. Schalte WebDAV **über HTTPS** ein und lass HTTP ausgeschaltet.
   - **Synology:** Paket **WebDAV Server** installieren, HTTPS aktivieren (Standard-Port 5006).
   - **QNAP:** **Systemsteuerung › Netzwerk- & Dateiservices › Win/MAC/NFS/WebDAV › WebDAV**.
2. Erstelle einen eigenen Benutzer und einen freigegebenen Ordner. Der Benutzer darf nur dort lesen und schreiben.
3. Richte ein gültiges Zertifikat für den Namen deines NAS ein, z. B. von Let's Encrypt. Die IP-Adresse funktioniert damit nicht.
4. Trage die Adresse **mit dem freigegebenen Ordner** ein, z. B. `https://nas.example.com:5006/backup/`. Auf der obersten Ebene kann Menea meist keinen Ordner anlegen.

Öffne das NAS wenn möglich nicht direkt zum Internet, sondern nutze ein VPN wie Tailscale.

## Server testen

Ersetze Adresse und Benutzer. `curl` fragt jedes Mal nach dem Passwort.

```sh
URL=https://menea.example.com
curl -i -u menea -X PROPFIND -H "Depth: 0" "$URL/"
```

Richtig ist **207**. Für den vollständigen Test mit Schreiben und Löschen:

```sh
echo test > test.txt
curl -i -u menea -X MKCOL "$URL/Test/"
curl -i -u menea -T test.txt "$URL/Test/test.txt"
curl -i -u menea "$URL/Test/test.txt"
curl -i -u menea -X DELETE "$URL/Test/"
```

Erwartet: 201, 201, 200 und 204. Bei Digest-Anmeldung ergänzt du `--digest`. Verwende kein `-k`: Es würde Zertifikatsfehler verstecken, an denen Menea scheitert.

## Wenn es nicht klappt

| Problem | Ursache und Lösung |
|---|---|
| 401 | Benutzername oder Passwort falsch. Bei Nextcloud das App-Passwort nehmen. |
| 301, 302, 307, 308 | Weiterleitung. Trage die Zieladresse direkt ein, mit `https://`, oder entferne die Login-Seite davor. |
| 403 | Keine Rechte im Ordner, oder ein Schutz (z. B. von Cloudflare) blockiert. |
| 404 oder 409 | Adresse falsch oder übergeordneter Ordner fehlt. |
| 405 | An dieser Adresse läuft kein WebDAV. Bei `MKCOL`: Der Ordner existiert schon. |
| Lesen geht, Schreiben nicht (404, 405 oder 5xx) | Oft fehlende Schreibrechte: `PUID` und `PGID` müssen zum Besitzer von `data` passen. Sonst Speicherplatz prüfen. |
| 502 | Der WebDAV-Server läuft nicht: `docker compose logs webdav` |
| Zertifikatsfehler | Name stimmt nicht, Zertifikat abgelaufen oder CA auf dem iPhone nicht vertraut. |
| Caddy bekommt kein Zertifikat | DNS zeigt nicht auf den Server oder Port 80/443 ist zu: `docker compose logs caddy` |
| Keine Verbindung | Tailscale auf dem iPhone verbunden? Im LAN: gleiches WLAN, und Menea darf auf das lokale Netzwerk zugreifen? |

## Aktualisieren

Die Versionen stehen fest in `docker-compose.yml`. Schau ab und zu nach neuen, besonders nach Sicherheitsupdates: [rclone](https://github.com/rclone/rclone/releases), [Caddy](https://github.com/caddyserver/caddy/releases), [cloudflared](https://github.com/cloudflare/cloudflared/releases). Trage die neue Nummer ein und führe aus:

```sh
docker compose pull
docker compose up -d
```

Deine Backups in `data` bleiben dabei erhalten.

## Sicherheit

- **Niemand kann deinen Wiederherstellungscode oder dein Backup-Passwort zurückholen**, auch nicht der Entwickler. Ohne sie sind die Backups wertlos. Bewahre sie getrennt vom iPhone und vom Server auf.
- **Eigener Benutzer für Menea**, mit eigenem, langem Passwort und nur mit Zugriff auf diesen Ordner.
- **Sichere auch den Server.** Kopiere `data` regelmässig an einen anderen Ort. Die Dateien sind bereits verschlüsselt.
- Wer das WebDAV-Login kennt, kann die Backups nicht lesen, aber **löschen**.
- Ändere `127.0.0.1:8080` in `docker-compose.yml` nicht. Dieser Port ist unverschlüsselt.
- `.env` und `auth/` enthalten Zugangsdaten. Lade sie nirgends hoch.
