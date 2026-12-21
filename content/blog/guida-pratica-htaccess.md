---
title: ".htaccess: guida pratica alle regole più utili"
date: 2026-12-21
description: "Come usare il file .htaccess su hosting Apache per gestire redirect, bloccare l'accesso a file sensibili, personalizzare le pagine di errore e attivare cache e compressione."
tags: ["Guide", "Web Dev"]
translationKey: "htaccess-practical-guide"
---

Se il tuo sito gira su un hosting Apache (la maggior parte dell'hosting condiviso, incluso quasi tutto quello dove vive WordPress), c'è un file che probabilmente hai già incontrato senza capire bene cosa facesse: **.htaccess**. Sta nella root del sito, inizia con un punto quindi è "nascosto" di default, e può fare cose molto concrete senza bisogno di toccare la configurazione del server o chiedere nulla al tuo hosting.

Vediamo le regole che uso più spesso, spiegate in modo che tu possa copiarle e adattarle senza doverne capire ogni singola riga — ma capendo almeno cosa succede se qualcosa va storto.

## Cos'è .htaccess e come funziona

**.htaccess** (sta per "hypertext access") è un file di configurazione che Apache legge ad ogni richiesta, cartella per cartella, a partire dalla root del sito. Non serve riavviare nulla: basta salvare il file e la modifica è già attiva alla richiesta successiva.

La cosa da capire bene è l'ordine: Apache valuta le regole dall'alto verso il basso, e in molti casi **la prima regola che corrisponde vince** e le successive vengono ignorate per quella richiesta.

<svg class="hi-diagram" width="260" height="280" viewBox="0 0 260 280" fill="none" xmlns="http://www.w3.org/2000/svg">
  <circle cx="40" cy="24" r="14" class="hi-muted-stroke" stroke-width="2"/>
  <line x1="40" y1="38" x2="40" y2="66" class="hi-muted-stroke" stroke-width="2"/>

  <rect x="0" y="66" width="80" height="40" rx="12" class="hi-fill hi-line" stroke-width="2"/>
  <line x1="40" y1="106" x2="40" y2="134" class="hi-muted-stroke" stroke-width="2"/>

  <rect x="0" y="134" width="80" height="40" rx="12" class="hi-fill hi-line" stroke-width="2"/>
  <line x1="40" y1="174" x2="40" y2="202" class="hi-muted-stroke" stroke-width="2"/>

  <rect x="0" y="202" width="80" height="40" rx="12" class="hi-fill hi-ink-stroke" stroke-width="2.5"/>
  <circle cx="66" cy="212" r="6" class="hi-accent-dot"/>

  <line x1="80" y1="222" x2="160" y2="222" class="hi-muted-stroke" stroke-width="2"/>
  <rect x="160" y="202" width="90" height="40" rx="12" class="hi-fill hi-line" stroke-width="2"/>
</svg>

Il cerchio in alto è la richiesta in arrivo, i tre box impilati sono le regole del file lette in ordine, quello scuro con il pallino giallo è la prima che corrisponde davvero, e il box a destra è il risultato che arriva al browser — le regole sotto quella evidenziata non vengono nemmeno considerate.

Un'altra cosa da sapere: su molti hosting condivisi .htaccess è l'**unico** modo che hai per cambiare il comportamento del server, perché non hai accesso ai file di configurazione principali di Apache. È per questo che è così diffuso, anche se su un server dove gestisci tu Apache (o Nginx) conviene mettere le stesse regole direttamente nella configurazione del virtual host, perché vengono lette una volta sola all'avvio invece che ad ogni richiesta.

## Redirect: da HTTP a HTTPS

Il redirect più comune, soprattutto dopo aver attivato un certificato SSL (vedi la guida a [Let's Encrypt e Certbot](/certbot-lets-encrypt-certificati-ssl-gratuiti/) se non l'hai ancora fatto):

```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

`RewriteEngine On` attiva il motore di riscrittura degli URL — senza questa riga nessuna regola `RewriteRule` funziona. `RewriteCond` è la condizione: qui dice "se la richiesta non è già in HTTPS". Il `R=301` è fondamentale per la SEO: è un redirect **permanente**, che dice a Google di aggiornare l'indice con la nuova versione invece di tenerle entrambe.

## Redirect: da www a non-www (o viceversa)

Avere sia `tuosito.it` che `www.tuosito.it` che rispondono entrambi senza redirect è un classico errore SEO: per i motori di ricerca sono due siti diversi, con contenuti duplicati. Si forza una sola versione:

```apache
RewriteEngine On
RewriteCond %{HTTP_HOST} ^www\.tuosito\.it$ [NC]
RewriteRule ^(.*)$ https://tuosito.it/$1 [L,R=301]
```

Il flag `[NC]` rende il controllo case-insensitive, `$1` nella regola riprende quello che la `RewriteRule` ha catturato tra parentesi nel pattern, cioè l'intero percorso richiesto dopo il dominio.

## Bloccare l'accesso a file e cartelle sensibili

Alcuni file non dovrebbero mai essere raggiungibili da browser: file di configurazione, backup lasciati per sbaglio, log. Un paio di regole che uso quasi ovunque:

```apache
<FilesMatch "\.(env|log|sql|bak|ini)$">
    Require all denied
</FilesMatch>

<Files "wp-config.php">
    Require all denied
</Files>
```

`<FilesMatch>` usa un'espressione regolare per intercettare tutti i file con quelle estensioni, ovunque si trovino nel sito. `Require all denied` è la sintassi moderna di Apache 2.4 (se il tuo hosting usa ancora Apache 2.2 la direttiva equivalente è `Deny from all`) e blocca l'accesso con un 403, chiunque sia a richiederlo. Il secondo blocco è specifico per `wp-config.php`: contiene le credenziali del database di WordPress, e anche se di norma non dovrebbe essere raggiungibile dall'esterno, aggiungere questa regola costa due righe e toglie un pensiero.

Occhio a un errore frequente: proteggere `wp-config.php` con una regola dentro la cartella `wp-admin` non serve a niente, perché il file sta nella root. Le regole in `.htaccess` valgono per la cartella in cui si trova il file e le sue sottocartelle, non per l'intero sito se il file è altrove.

## Pagine di errore personalizzate

Una 404 di default fa un pessimo servizio sia agli utenti che alla SEO (una pagina di errore ben fatta con link alla home o alla ricerca riduce il tasso di abbandono):

```apache
ErrorDocument 404 /404.html
ErrorDocument 500 /500.html
```

Il percorso è relativo alla root del sito, e il file deve esistere davvero: se `/404.html` non c'è, Apache mostra comunque l'errore di default, solo con un avviso in più nei log.

## Cache e compressione per velocizzare il sito

Due direttive che da sole fanno spesso più differenza di ore passate a ottimizzare immagini:

```apache
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/css application/javascript application/json
</IfModule>

<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpeg "access plus 1 month"
    ExpiresByType image/png "access plus 1 month"
    ExpiresByType text/css "access plus 1 week"
    ExpiresByType application/javascript "access plus 1 week"
</IfModule>
```

Il blocco `mod_deflate` comprime la risposta prima di inviarla al browser: per file testuali come HTML, CSS e JS il risparmio di banda è spesso del 70-80%. Il blocco `mod_expires` dice al browser per quanto tempo può tenere una risorsa in cache locale senza richiederla di nuovo al server — utile soprattutto per immagini e asset statici che cambiano raramente. L'`<IfModule>` attorno a ogni blocco è una precauzione: se il modulo non è attivo sul server, Apache ignora semplicemente quelle righe invece di dare errore.

## Come evitare il 500 Internal Server Error

L'errore più frequente con .htaccess non è una regola sbagliata che non funziona come previsto, è una regola che manda in crash l'intero sito con un 500. Succede quasi sempre per due motivi:

- **Un modulo non disponibile**: se usi `RewriteEngine` ma `mod_rewrite` non è attivo sul server (raro ma capita su hosting molto economici), ottieni un 500 immediato. Avvolgere le regole di rewrite in `<IfModule mod_rewrite.c>` evita il problema.
- **Sintassi non valida**: una parentesi non chiusa, una regex malformata, un flag scritto male. Apache non "ignora e prova ad andare avanti": blocca tutto il sito finché non correggi.

Per questo la regola pratica è: **non modificare mai il file in produzione senza un backup**. Prima di salvare, copia il contenuto attuale da qualche parte (anche solo in un file di testo a fianco), modifica, testa. Se qualcosa va storto e non hai più accesso nemmeno al pannello di hosting per colpa del 500, la via d'uscita è sempre la stessa: connettersi via FTP o SSH e rinominare il file `.htaccess` in qualcosa come `.htaccess.bak`, che fa tornare il sito online con le regole di default mentre capisci cosa hai sbagliato.

## In sintesi

.htaccess non è un file da temere, ma nemmeno da modificare a caso copiando regole trovate online senza capirle. Le quattro cose che vale davvero la pena ricordare: le regole si leggono dall'alto in basso e la prima che corrisponde vince; i redirect verso HTTPS e verso una sola versione del dominio (www o non-www) sono quasi sempre da avere; bloccare file sensibili come `.env` e `wp-config.php` costa pochissimo e previene problemi seri; e prima di salvare qualsiasi modifica in produzione, tieniti sempre una copia di backup del file così com'era.
