---
title: "Redis: guida pratica alla cache in memoria"
date: 2026-12-28
description: "Cos'è Redis, come funziona come cache in memoria, quando ha senso metterlo davanti a un sito WordPress o un'app web, e come installarlo e usarlo in pratica."
tags: ["Guide", "Linux"]
translationKey: "redis-caching-guide"
---

Quando un sito o un'app web rallenta, il primo sospettato è quasi sempre lo stesso: il database. Ogni pagina che fa tre, quattro, dieci query per essere generata, moltiplicato per centinaia di visite al minuto, diventa in fretta il vero collo di bottiglia — molto prima della CPU o della RAM del server.

**Redis** è uno degli strumenti più efficaci per risolvere questo problema, ma anche uno dei più fraintesi: c'è chi lo installa pensando risolva tutto da solo, e chi lo evita perché "sembra complicato". Vediamo cos'è davvero, quando ha senso usarlo e come configurarlo in pratica.

## Cos'è Redis, in due frasi

Redis è un **database chiave-valore in memoria**: invece di leggere e scrivere dati dal disco come fa MySQL o PostgreSQL, tiene tutto in RAM. Questo lo rende ordini di grandezza più veloce per operazioni semplici (leggere/scrivere un valore dato una chiave), al costo di essere pensato per dati che puoi permetterti di perdere o rigenerare facilmente — non per sostituire il tuo database principale.

<svg class="hi-diagram" width="300" height="250" viewBox="0 0 300 250" fill="none" xmlns="http://www.w3.org/2000/svg">
  <circle cx="30" cy="40" r="14" class="hi-muted-stroke" stroke-width="2"/>
  <line x1="44" y1="40" x2="90" y2="40" class="hi-muted-stroke" stroke-width="2"/>
  <rect x="90" y="20" width="90" height="40" rx="10" class="hi-fill hi-line" stroke-width="2"/>
  <line x1="180" y1="40" x2="230" y2="40" class="hi-muted-stroke" stroke-width="2" stroke-dasharray="4 4"/>
  <rect x="230" y="20" width="55" height="40" rx="10" class="hi-fill hi-line" stroke-width="2"/>

  <circle cx="30" cy="150" r="14" class="hi-muted-stroke" stroke-width="2"/>
  <line x1="44" y1="150" x2="90" y2="150" class="hi-muted-stroke" stroke-width="2"/>
  <rect x="90" y="130" width="90" height="40" rx="10" class="hi-fill hi-line" stroke-width="2"/>
  <line x1="180" y1="150" x2="215" y2="150" class="hi-line" stroke-width="2"/>
  <rect x="215" y="130" width="65" height="40" rx="12" class="hi-fill hi-ink-stroke" stroke-width="2.5"/>
  <circle cx="270" cy="138" r="5" class="hi-accent-dot"/>
  <line x1="247" y1="170" x2="247" y2="210" class="hi-muted-stroke" stroke-width="2" stroke-dasharray="4 4"/>
  <rect x="215" y="210" width="65" height="30" rx="8" class="hi-fill hi-line" stroke-width="2"/>
</svg>

In alto, senza cache: il client chiede una pagina all'app, che per generarla deve sempre interrogare il database — ogni singola volta. In basso, con Redis: l'app chiede prima a Redis (il box con il pallino di accento, il punto dove si decide se la richiesta sarà veloce o lenta). Solo se Redis non ha la risposta pronta (cache miss), l'app scende fino al database, la salva in Redis e la restituisce — la volta dopo sarà già pronta in memoria.

Questo pattern si chiama **cache-aside** (o lazy loading) ed è il modo più comune di usare Redis: non sostituisce il database, gli sta davanti per assorbire le letture ripetute.

## Installazione su Ubuntu/Debian

```
sudo apt update
sudo apt install redis-server
```

Da pacchetto, Redis viene già configurato per partire come servizio gestito da `systemd` (se non hai dimestichezza con `systemctl`, ne parlo nella [guida a systemd](/systemd-gestire-servizi-linux/)):

```
sudo systemctl enable --now redis-server
sudo systemctl status redis-server
```

Verifica che risponda con `redis-cli`, il client a riga di comando incluso nel pacchetto:

```
redis-cli ping
```

Se risponde `PONG`, Redis è su e funzionante.

## Provarlo da riga di comando

Prima di collegarlo a qualsiasi applicazione, vale la pena capire le operazioni di base direttamente dalla shell interattiva di `redis-cli`:

```
127.0.0.1:6379> SET saluto "ciao mondo"
OK
127.0.0.1:6379> GET saluto
"ciao mondo"
127.0.0.1:6379> EXPIRE saluto 60
(integer) 1
127.0.0.1:6379> TTL saluto
(integer) 57
```

`SET` e `GET` sono le operazioni più elementari: scrivi e leggi un valore associato a una chiave. `EXPIRE` è quella che rende Redis utile come cache: imposta un tempo di vita (TTL, time to live) dopo il quale la chiave scompare da sola, senza bisogno di cancellarla manualmente. `TTL` ti dice quanti secondi mancano alla scadenza.

Per vedere quanta memoria sta effettivamente usando Redis in un dato momento:

```
redis-cli info memory | grep used_memory_human
```

## Usarlo come cache per WordPress

Il caso d'uso più comune per chi gestisce siti WordPress è usare Redis come **object cache**, al posto della cache transiente di default che WordPress salva nel database stesso (un controsenso, se l'obiettivo è ridurre il carico sul database).

Il modo più semplice è installare un plugin come **Redis Object Cache**, che si occupa di scrivere il file `object-cache.php` nella cartella `wp-content` (il cosiddetto "drop-in", un file che WordPress carica automaticamente se presente). In `wp-config.php` basta aggiungere, prima della riga `/* That's all, stop editing! */`:

```php
define('WP_REDIS_HOST', '127.0.0.1');
define('WP_REDIS_PORT', 6379);
define('WP_CACHE', true);
```

Dopo aver attivato il plugin, nella sua schermata di stato dovresti vedere "Connected" e un contatore di hit/miss che cresce a ogni richiesta. Da quel momento, query ripetute (menu, opzioni, oggetti di WordPress caricati di continuo) vengono servite da Redis invece che dal database a ogni singola richiesta — è spesso il singolo intervento con il miglior rapporto tra sforzo e guadagno se hai già seguito i consigli base di [ottimizzazione delle performance](/sito-wordpress-lento-ecco-come-aumentare-le-performance/) e il sito resta comunque lento sotto carico.

## Il pattern cache-aside in codice

Se stai scrivendo un'applicazione PHP tua (non WordPress), il pattern è sempre lo stesso visto nel diagramma: prima controlli la cache, solo se manca interroghi il database e salvi il risultato per la prossima volta.

```php
$redis = new Redis();
$redis->connect('127.0.0.1', 6379);

function getUtente($id, $redis, $pdo) {
    $chiave = "utente:$id";
    $cache = $redis->get($chiave);

    if ($cache !== false) {
        return json_decode($cache, true);
    }

    $stmt = $pdo->prepare('SELECT * FROM utenti WHERE id = ?');
    $stmt->execute([$id]);
    $utente = $stmt->fetch();

    $redis->setex($chiave, 300, json_encode($utente));

    return $utente;
}
```

`setex` è semplicemente `set` con un TTL in un solo comando (qui 300 secondi). Il punto chiave è scegliere un TTL coerente con quanto spesso quel dato cambia: troppo corto e la cache serve a poco, troppo lungo e rischi di mostrare dati vecchi dopo un aggiornamento.

## Persistenza: Redis non è un database come gli altri

Per default Redis tiene tutto in RAM e salva periodicamente uno snapshot su disco (file RDB), ma non è pensato per garanzie forti come quelle di un database relazionale. Se il processo si riavvia tra uno snapshot e l'altro, perdi le scritture più recenti.

Per un uso come cache questo non è un problema: nel peggiore dei casi, qualche chiave sparisce e viene rigenerata al prossimo cache miss, esattamente come previsto dal pattern cache-aside. Se invece ti serve usare Redis per dati che non puoi permetterti di perdere (code di messaggi, sessioni critiche), esiste la modalità **AOF** (Append Only File, che registra ogni scrittura su disco), ma è un passo in più da valutare consapevolmente, non il default.

## Sicurezza: non esporre Redis su internet

Per default Redis non ha né autenticazione né cifratura, e ascolta su tutte le interfacce se non diversamente configurato — una combinazione pericolosa se la porta 6379 finisce esposta pubblicamente: chiunque la trovi può leggere e scrivere dati, o nel peggiore dei casi usarla come punto d'appoggio per compromettere il server.

Due accorgimenti minimi nel file `/etc/redis/redis.conf`:

```
bind 127.0.0.1 -::1
requirepass "una-password-lunga-e-casuale"
```

`bind` limita Redis a rispondere solo a connessioni locali (il caso tipico: l'app e Redis stanno sullo stesso server). `requirepass` aggiunge comunque una password, utile come seconda linea di difesa. Dopo aver modificato la configurazione:

```
sudo systemctl restart redis-server
```

Se per qualche motivo Redis deve essere raggiungibile da un altro server (es. un'architettura con più macchine), meglio tenerlo comunque dietro un firewall che permetta la connessione solo dall'IP dell'applicativo — ne ho parlato nella [guida a UFW](/ufw-firewall-ubuntu-guida/).

## Quando NON ti serve Redis

Vale la pena dirlo chiaramente: su un sito con poche centinaia di visite al giorno e un hosting decente, Redis probabilmente non cambierà nulla che tu possa percepire, e aggiunge un servizio in più da tenere aggiornato e monitorare. Ha senso introdurlo quando hai già verificato, con strumenti come `htop` o i log lenti del database, che le query ripetute sono davvero il collo di bottiglia — non come primo intervento "perché tutti i siti veloci usano Redis".

## In sintesi

Redis non è magia: è una mappa chiave-valore tenuta in RAM, velocissima per letture ripetute e pensata per dati che puoi rigenerare al bisogno. Il pattern da ricordare è uno solo, cache-aside: controlla Redis, se manca vai al database e salva il risultato con un TTL sensato. Che tu lo usi tramite un plugin su WordPress o scritto a mano in un'app PHP, il principio non cambia — e con `bind` e `requirepass` configurati correttamente, resta anche sicuro.
