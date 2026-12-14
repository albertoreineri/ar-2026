---
title: "Nginx come reverse proxy: guida pratica"
date: 2026-12-14
description: "Come usare Nginx come reverse proxy per far convivere più applicazioni su un solo server: configurazione, header da passare, HTTPS con Let's Encrypt e WebSocket."
tags: ["Guide", "Linux"]
translationKey: "nginx-reverse-proxy"
---

Prima o poi arriva il momento in cui un solo server deve ospitare più di un'applicazione: il sito principale, un'app Node.js, una dashboard interna, magari un'API scritta in un linguaggio diverso. Tutte vogliono rispondere sulla porta 80/443, ma una porta può essere occupata da un solo processo alla volta.

La soluzione standard è mettere **Nginx** davanti a tutto come **reverse proxy**: un unico punto d'ingresso che riceve le richieste e le smista verso l'applicazione giusta, in base al dominio o al percorso richiesto. Vediamo come configurarlo bene, evitando gli errori più comuni.

## Reverse proxy, in due frasi

Un proxy "normale" (forward proxy) sta davanti al client e nasconde chi sta facendo la richiesta. Un **reverse proxy** fa l'esatto contrario: sta davanti al server e nasconde quale applicazione sta effettivamente rispondendo. Il client parla solo con Nginx, che poi inoltra la richiesta al servizio corretto e ne restituisce la risposta, senza che il client sappia nulla di cosa succede dietro le quinte.

<svg class="hi-diagram" width="300" height="220" viewBox="0 0 300 220" fill="none" xmlns="http://www.w3.org/2000/svg">
  <circle cx="35" cy="40" r="16" class="hi-muted-stroke" stroke-width="2"/>
  <line x1="51" y1="48" x2="95" y2="80" class="hi-muted-stroke" stroke-width="2"/>

  <rect x="95" y="60" width="110" height="60" rx="14" class="hi-fill hi-ink-stroke" stroke-width="2.5"/>
  <circle cx="178" cy="78" r="6" class="hi-accent-dot"/>

  <line x1="150" y1="120" x2="60" y2="165" class="hi-line" stroke-width="2"/>
  <line x1="150" y1="120" x2="150" y2="165" class="hi-line" stroke-width="2"/>
  <line x1="150" y1="120" x2="240" y2="165" class="hi-line" stroke-width="2"/>

  <rect x="20" y="165" width="80" height="40" rx="10" class="hi-fill hi-line" stroke-width="2"/>
  <rect x="110" y="165" width="80" height="40" rx="10" class="hi-fill hi-line" stroke-width="2"/>
  <rect x="200" y="165" width="80" height="40" rx="10" class="hi-fill hi-line" stroke-width="2"/>
</svg>

Il cerchio in alto a sinistra è il client, il box scuro al centro è Nginx (con il pallino di accento perché è il punto che prende le decisioni), e i tre box in basso sono le applicazioni reali che girano sullo stesso server su porte diverse — quella con cui Nginx dialoga davvero.

I vantaggi pratici di questo schema sono concreti:

- **Un dominio, più app**: puoi far girare `app.tuosito.it` su una porta interna e `api.tuosito.it` su un'altra, mentre all'esterno sembrano due siti separati con URL puliti.
- **HTTPS centralizzato**: il certificato SSL lo gestisce Nginx, le app dietro possono parlare tranquillamente in HTTP semplice sulla rete interna.
- **Un solo punto da proteggere**: rate limiting, header di sicurezza, log degli accessi si configurano in un posto solo, non in ogni singola applicazione.

## Il blocco di configurazione minimo

Le configurazioni di Nginx su Debian/Ubuntu vivono tipicamente in `/etc/nginx/sites-available/`, con un link simbolico dentro `/etc/nginx/sites-enabled/` per attivarle. Supponiamo di avere un'app Node.js che gira in locale sulla porta 3000, e vogliamo esporla su `app.tuodominio.it`:

```nginx
server {
    listen 80;
    server_name app.tuodominio.it;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

La direttiva chiave è `proxy_pass`: dice a Nginx dove inoltrare la richiesta. Tutto il resto del blocco `location` serve a passare correttamente le informazioni che altrimenti andrebbero perse.

## Perché quegli header sono obbligatori, non opzionali

Questa è la parte che quasi tutti saltano la prima volta, salvo poi passare ore a capire perché l'app dietro al proxy si comporta in modo strano.

Quando Nginx inoltra una richiesta, dal punto di vista dell'applicazione a riceverla è **Nginx stesso**, non il client originale. Senza gli header giusti, l'app vede ogni richiesta arrivare da `127.0.0.1` e con l'host sbagliato, con conseguenze molto concrete:

- **`Host $host`**: senza questo header, l'applicazione non sa più per quale dominio sta rispondendo — un problema serio se genera link assoluti o fa redirect.
- **`X-Real-IP` e `X-Forwarded-For`**: senza questi, nei log dell'app vedrai sempre e solo l'IP interno di Nginx. Se fai rate limiting o banning per IP a livello applicativo (pensa a Fail2ban che legge i log di un'app web), diventa inutile: tutti gli IP sembrano uguali.
- **`X-Forwarded-Proto`**: dice all'app se la richiesta originale era HTTP o HTTPS. Molti framework usano questo header per decidere se generare link con `https://` oppure no — ometterlo è una causa classica di "mixed content" o redirect loop quando si aggiunge HTTPS in un secondo momento.

## Aggiungere HTTPS con Let's Encrypt

Se hai già seguito la guida a [Let's Encrypt e Certbot](/certbot-lets-encrypt-certificati-ssl-gratuiti/), il procedimento qui è identico: Certbot individua da solo i blocchi `server` di Nginx e modifica la configurazione per te.

```
sudo certbot --nginx -d app.tuodominio.it
```

Il risultato è che Certbot aggiunge un blocco `listen 443 ssl` con i percorsi ai certificati, e di solito imposta anche un redirect automatico da HTTP a HTTPS. La parte di `proxy_pass` e degli header visti sopra resta invariata: Nginx continua a parlare in HTTP semplice con l'app dietro, è solo la parte rivolta al client a diventare cifrata.

## Più applicazioni sullo stesso server

Il caso d'uso più comune è avere più blocchi `server`, uno per dominio o sottodominio, ognuno che punta a una porta diversa:

```nginx
server {
    listen 443 ssl;
    server_name app.tuodominio.it;
    # ... certificati SSL ...

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 443 ssl;
    server_name api.tuodominio.it;
    # ... certificati SSL ...

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Nginx usa l'header `Host` della richiesta in arrivo per capire quale blocco `server` deve gestirla (è la stessa tecnica, **SNI**, che permette di avere più certificati SSL su un solo IP). Ogni applicazione resta isolata sulla sua porta interna, senza nemmeno sapere che esistono le altre.

Puoi anche smistare per **percorso** invece che per dominio, utile se vuoi tenere tutto sotto un unico dominio:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:4000/;
}

location / {
    proxy_pass http://127.0.0.1:3000;
}
```

Attenzione allo slash finale in `proxy_pass`: con lo slash (`http://127.0.0.1:4000/`), Nginx rimuove il prefisso `/api/` prima di inoltrare la richiesta; senza slash, lo lascia intatto. È una delle sorgenti di confusione più frequenti quando qualcosa risponde 404 "senza motivo".

## Il caso particolare di WebSocket

Se l'app dietro il proxy usa WebSocket (chat in tempo reale, notifiche push, strumenti di live-reload in sviluppo), la configurazione base non basta: per default Nginx chiude le connessioni che restano aperte troppo a lungo, ed è esattamente quello che fa un WebSocket.

Serve aggiungere due header che gestiscono l'upgrade del protocollo:

```nginx
location /socket/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

`proxy_http_version 1.1` è necessario perché l'upgrade del protocollo non esiste in HTTP/1.0 (il default storico di Nginx verso i backend), mentre gli header `Upgrade` e `Connection` sono quelli che dicono esplicitamente "questa non è una richiesta normale, tienila aperta".

## Verificare e ricaricare la configurazione

Un'ultima accortezza che evita downtime inutili: non riavviare mai Nginx alla cieca dopo una modifica. Prima testa la sintassi:

```
sudo nginx -t
```

Se il test passa, ricarica la configurazione senza interrompere le connessioni attive:

```
sudo systemctl reload nginx
```

`reload` fa sì che Nginx rilegga la configurazione e la applichi alle nuove connessioni, mentre quelle già aperte finiscono di essere servite con la configurazione precedente — a differenza di `restart`, che le taglia di netto.

## In sintesi

Mettere Nginx davanti alle tue applicazioni come reverse proxy non è complicato, ma richiede di ricordare tre cose: passare sempre gli header `Host`, `X-Real-IP` e `X-Forwarded-Proto` perché l'app dietro non ha altro modo di sapere chi sta chiedendo cosa; gestire WebSocket separatamente se ti serve; e testare sempre la configurazione con `nginx -t` prima di ricaricare. Con questi tre punti puoi far convivere tutte le app che vuoi su un solo server, con un unico punto per gestire domini, certificati e sicurezza.
