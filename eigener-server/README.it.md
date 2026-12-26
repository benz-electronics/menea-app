# Menea con il tuo server

Menea può salvare i suoi backup su qualsiasi server WebDAV gestito da te. I file (`.mybody`, alcune centinaia di KB ciascuno) vengono **crittografati sull'iPhone** prima di essere caricati. Il server vede solo dimensione, ora e nome del file (data e un ID casuale del dispositivo), oltre all'identificativo del tuo codice di recupero (i suoi primi 4 caratteri).

Per ogni dispositivo Menea conserva 7 backup giornalieri e 6 mensili.

## Quale soluzione fa per te?

| Hai ... | Scegli |
|---|---|
| Nextcloud | [Nextcloud](#nextcloud), Docker non serve |
| un NAS | [NAS](#nas-synology-qnap-e-altri), Docker non serve |
| un server e un dominio, porte 80 e 443 raggiungibili | [Docker con il tuo dominio](#docker-con-il-tuo-dominio) |
| un server a casa che non deve essere esposto a Internet | [Solo a casa](#solo-a-casa-tailscale-o-lan) |
| un dominio su Cloudflare, ma nessuna porta aperta | [Cloudflare Tunnel](#cloudflare-tunnel) |

## Cosa deve saper fare il server

- **HTTPS** con un certificato ritenuto attendibile da iOS. Un certificato autofirmato funziona solo se la tua CA è installata sull'iPhone e contrassegnata come attendibile.
- Accesso con nome utente e password (Basic o Digest)
- I metodi `MKCOL`, `PROPFIND` (Depth 0 e 1), `PUT`, `GET`, `DELETE`
- **Nessun reindirizzamento**: Menea non li segue. Una pagina di login posta davanti (ad es. Cloudflare Access, Authelia) blocca l'app.

## Inserire il server in Menea

**Impostazioni › Esportazione e backup › Archivio personale › Server personale**

- **Indirizzo**, ad es. `https://menea.example.com/`
- **Nome utente** e **password**

Menea vi crea la cartella `Menea`. Se l'indirizzo termina già con `Menea`, viene usata quella cartella.

## Docker: preparazione

Vale per tutte e tre le soluzioni con Docker. Ti serve Docker con Compose. I comandi sono pensati per Linux.

1. Copia questa cartella sul tuo server ed entraci.
2. Crea le cartelle e la configurazione:

   ```sh
   mkdir -p data auth
   cp .env.example .env
   chmod 600 .env
   id -u; id -g
   ```

   Inserisci i due numeri in `.env`, in `PUID` e `PGID`. Fallo come utente normale, non come root.
3. Crea l'utente `menea`. Ti verrà chiesta la password; scegline una lunga e casuale:

   ```sh
   docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD/auth:/auth" \
     httpd:2.4-alpine htpasswd -cB /auth/users.htpasswd menea
   chmod 600 auth/users.htpasswd
   ```

   `-c` ricrea il file da zero. Ometti questa opzione se in seguito aggiungi altri utenti o cambi una password. Tutti gli utenti vedono gli stessi file.

Senza il file `auth/users.htpasswd` il server WebDAV non si avvia correttamente. Esegui quindi prima questo passaggio.

## Docker con il tuo dominio

Caddy ottiene e rinnova il certificato automaticamente.

1. Fai puntare la voce DNS del tuo dominio (A, con IPv6 anche AAAA) al tuo server.
2. Rendi raggiungibili le porte **80 e 443** (firewall e, a casa, inoltro delle porte nel router).
3. Imposta in `.env`:

   ```
   COMPOSE_PROFILES=domain
   MENEA_DOMAIN=menea.example.com
   ```
4. Avvia e controlla il log:

   ```sh
   docker compose up -d
   docker compose logs -f
   ```
5. [Prova il server](#provare-il-server) e inserisci `https://menea.example.com/` in Menea.

## Solo a casa: Tailscale o LAN

### Tailscale (consigliato)

Il tuo server è raggiungibile solo dai tuoi dispositivi, anche fuori casa, e ha comunque un certificato valido.

1. Installa Tailscale sul server e sull'iPhone, con lo stesso tailnet.
2. Nell'amministrazione di Tailscale, in **DNS**, attiva MagicDNS e **HTTPS Certificates**. Il nome del dispositivo comparirà così in un registro pubblico dei certificati; scegli quindi un nome neutro.
3. Lascia vuoto il profilo in `.env`: `COMPOSE_PROFILES=`
4. Avvia:

   ```sh
   docker compose up -d
   sudo tailscale serve --bg 8080
   tailscale serve status
   ```
5. Inserisci in Menea l'indirizzo visualizzato, ad es. `https://server.tailnet-name.ts.net/`.

Tailscale deve essere connesso sull'iPhone quando Menea esegue il backup. Usa `serve`, non `funnel`: Funnel rende pubblico il server.

### Solo LAN con la tua CA

Per utenti esperti. Ti serve un nome che il tuo router o il DNS locale associ al server, ad es. `menea.home.arpa`.

1. Imposta in `.env` `COMPOSE_PROFILES=domain` e `MENEA_DOMAIN=menea.home.arpa`.
2. In `caddy/Caddyfile` togli il `#` davanti a `tls internal`.
3. Avvia e copia fuori il certificato della CA:

   ```sh
   docker compose up -d
   docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./root.crt
   ```
4. Invia `root.crt` al tuo iPhone (ad es. con AirDrop) e installa il profilo in **Impostazioni › Generali › VPN e gestione dispositivi**.
5. Attivalo in **Impostazioni › Generali › Info › Attendibilità certificati**.

Da quel momento il tuo iPhone considera attendibile ogni certificato di questa CA. Non dare mai a nessuno la cartella `/data` di Caddy: contiene la chiave privata della CA.

## Cloudflare Tunnel

Nessuna porta aperta, niente Caddy. Ti serve un dominio gestito su Cloudflare.

**Buono a sapersi:** la connessione TLS termina presso Cloudflare. Cloudflare potrebbe quindi vedere le tue credenziali WebDAV e i file crittografati, ma non il loro contenuto. Se non lo vuoi, scegli Tailscale o il tuo dominio con Caddy.

1. Nella dashboard di Cloudflare apri **Networking › Tunnels** e crea un tunnel.
2. Dal comando di installazione visualizzato copia solo il token e imposta in `.env`:

   ```
   COMPOSE_PROFILES=tunnel
   TUNNEL_TOKEN=il-tuo-token
   ```
3. Avvia con `docker compose up -d`.
4. Nel tunnel, in **Routes**, aggiungi una **Published application**:
   - Hostname: `menea.example.com`
   - Service URL: `http://webdav:8080`
5. [Prova il server](#provare-il-server) e inserisci `https://menea.example.com/` in Menea.

- **Niente Cloudflare Access davanti:** la pagina di login blocca Menea. Se il nome è già dietro Access, serve una regola Bypass. A quel punto resta solo la password WebDAV a proteggere l'accesso.
- Anche la protezione dai bot e le challenge possono bloccare l'app. Escludi il nome host da questi controlli.
- Il limite di caricamento di Cloudflare (100 MB per richiesta nel piano gratuito) non ha importanza; i backup sono molto più piccoli.

## Nextcloud

1. In Nextcloud crea una **password per app** per Menea in **Impostazioni › Sicurezza**.
2. Inserisci in Menea:
   - Indirizzo: `https://cloud.example.com/remote.php/dav/files/USERNAME/`
   - Nome utente: il tuo utente Nextcloud
   - Password: la password per app

Sostituisci `USERNAME` con il tuo nome utente. L'indirizzo esatto si trova nell'app File, in basso a sinistra nelle impostazioni. Se Nextcloud si trova in una sottocartella, anche questa fa parte dell'indirizzo: `https://example.com/nextcloud/remote.php/...`

## NAS (Synology, QNAP e altri)

I nomi dei menu cambiano a seconda della versione.

1. Attiva WebDAV **tramite HTTPS** e lascia HTTP disattivato.
   - **Synology:** installa il pacchetto **WebDAV Server** e attiva HTTPS (porta standard 5006).
   - **QNAP:** **Pannello di controllo › Servizi di rete e file › Win/Mac/NFS/WebDAV › WebDAV**.
2. Crea un utente apposito e una cartella condivisa. L'utente deve poter leggere e scrivere solo lì.
3. Configura un certificato valido per il nome del tuo NAS, ad es. di Let's Encrypt. Con questo certificato l'indirizzo IP non funziona.
4. Inserisci l'indirizzo **con la cartella condivisa**, ad es. `https://nas.example.com:5006/backup/`. Al livello più alto Menea di solito non può creare cartelle.

Se possibile, non esporre il NAS direttamente a Internet, ma usa una VPN come Tailscale.

## Provare il server

Sostituisci indirizzo e utente. `curl` chiede ogni volta la password.

```sh
URL=https://menea.example.com
curl -i -u menea -X PROPFIND -H "Depth: 0" "$URL/"
```

La risposta corretta è **207**. Per la prova completa con scrittura ed eliminazione:

```sh
echo test > test.txt
curl -i -u menea -X MKCOL "$URL/Test/"
curl -i -u menea -T test.txt "$URL/Test/test.txt"
curl -i -u menea "$URL/Test/test.txt"
curl -i -u menea -X DELETE "$URL/Test/"
```

Risposte attese: 201, 201, 200 e 204. Con l'accesso Digest aggiungi `--digest`. Non usare `-k`: nasconderebbe errori di certificato che impediscono a Menea di funzionare.

## Se non funziona

| Problema | Causa e soluzione |
|---|---|
| 401 | Nome utente o password errati. Con Nextcloud usa la password per app. |
| 301, 302, 307, 308 | Reindirizzamento. Inserisci direttamente l'indirizzo di destinazione, con `https://`, oppure togli la pagina di login posta davanti. |
| 403 | Nessun permesso nella cartella, oppure una protezione (ad es. di Cloudflare) blocca l'accesso. |
| 404 o 409 | Indirizzo errato o cartella superiore mancante. |
| 405 | A questo indirizzo non è attivo alcun WebDAV. Con `MKCOL`: la cartella esiste già. |
| La lettura funziona, la scrittura no (404, 405 o 5xx) | Spesso mancano i permessi di scrittura: `PUID` e `PGID` devono corrispondere al proprietario di `data`. Altrimenti controlla lo spazio di archiviazione. |
| 502 | Il server WebDAV non è in funzione: `docker compose logs webdav` |
| Errore di certificato | Il nome non corrisponde, il certificato è scaduto o la CA non è considerata attendibile sull'iPhone. |
| Caddy non ottiene il certificato | Il DNS non punta al server o la porta 80/443 è chiusa: `docker compose logs caddy` |
| Nessuna connessione | Tailscale è connesso sull'iPhone? In LAN: il Wi-Fi è lo stesso e Menea può accedere alla rete locale? |

## Aggiornare

Le versioni sono fissate in `docker-compose.yml`. Controlla di tanto in tanto se ce ne sono di nuove, soprattutto aggiornamenti di sicurezza: [rclone](https://github.com/rclone/rclone/releases), [Caddy](https://github.com/caddyserver/caddy/releases), [cloudflared](https://github.com/cloudflare/cloudflared/releases). Inserisci il nuovo numero ed esegui:

```sh
docker compose pull
docker compose up -d
```

I tuoi backup in `data` vengono mantenuti.

## Sicurezza

- **Nessuno può recuperare il tuo codice di recupero o la tua password di backup**, nemmeno lo sviluppatore. Senza di essi i backup sono inutilizzabili. Conservali separati dall'iPhone e dal server.
- **Un utente apposito per Menea**, con una propria password lunga e con accesso solo a questa cartella.
- **Fai un backup anche del server.** Copia regolarmente `data` in un altro posto. I file sono già crittografati.
- Chi conosce le credenziali WebDAV non può leggere i backup, ma può **eliminarli**.
- Non modificare `127.0.0.1:8080` in `docker-compose.yml`. Questa porta non è crittografata.
- `.env` e `auth/` contengono dati di accesso. Non caricarli da nessuna parte.
