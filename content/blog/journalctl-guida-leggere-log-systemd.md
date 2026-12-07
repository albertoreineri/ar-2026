---
title: "journalctl: la guida pratica per leggere i log di systemd"
date: 2026-12-07
description: "Come usare journalctl per trovare l'errore giusto tra migliaia di righe di log: filtri per servizio, tempo e priorità, seguire i log in tempo reale e gestire lo spazio occupato."
tags: ["Guide", "Linux"]
translationKey: "journalctl-read-systemd-logs"
---

Un servizio non parte, oppure parte e poi muore da solo dopo qualche secondo. Il comando riflesso è `systemctl status nomeservizio`, che ti dà due o tre righe di log e lo stato del processo. Utile, ma spesso non basta: l'errore vero è successo qualche riga più indietro, o è sparito dallo schermo perché il servizio ha riprovato ad avviarsi dieci volte. A quel punto serve **journalctl**, lo strumento che legge il journal di systemd — il registro centralizzato dove finiscono i log di (quasi) tutto quello che succede sulla macchina.

Se usi systemd (e se sei su Debian, Ubuntu, Fedora, AlmaLinux o Rocky recenti, lo usi) hai già journalctl installato, nessun pacchetto da aggiungere. Il problema non è installarlo, è sapere come interrogarlo senza affogare in output infinito.

## Cos'è il journal, in due parole

systemd non si limita ad avviare e fermare i servizi: raccoglie anche tutto quello che scrivono su stdout/stderr, più i messaggi del kernel e quelli di autenticazione, e li scrive in un formato binario indicizzato chiamato journal. "Binario indicizzato" è la parte interessante: a differenza dei vecchi file di testo in `/var/log/*.log`, il journal si può interrogare per campi — servizio, priorità, intervallo di tempo, utente — senza dover scrivere `grep` e sperare che il formato del timestamp sia quello giusto.

<svg class="hi-diagram" width="300" height="220" viewBox="0 0 300 220" fill="none" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="80" height="44" rx="12" class="hi-fill hi-line" stroke-width="2"/>
  <rect x="110" y="10" width="80" height="44" rx="12" class="hi-fill hi-line" stroke-width="2"/>
  <rect x="210" y="10" width="80" height="44" rx="12" class="hi-fill hi-line" stroke-width="2"/>

  <line x1="50" y1="54" x2="150" y2="110" class="hi-muted-stroke" stroke-width="2"/>
  <line x1="150" y1="54" x2="150" y2="110" class="hi-muted-stroke" stroke-width="2"/>
  <line x1="250" y1="54" x2="150" y2="110" class="hi-muted-stroke" stroke-width="2"/>

  <rect x="80" y="110" width="140" height="50" rx="14" class="hi-fill hi-ink-stroke" stroke-width="2.5"/>
  <circle cx="95" cy="125" r="5" class="hi-accent-dot"/>
  <rect x="110" y="122" width="90" height="6" rx="3" class="hi-bar"/>
  <rect x="110" y="134" width="60" height="6" rx="3" class="hi-bar"/>
  <rect x="110" y="146" width="75" height="6" rx="3" class="hi-bar"/>

  <line x1="150" y1="160" x2="150" y2="190" class="hi-muted-stroke" stroke-width="2"/>
  <rect x="90" y="190" width="120" height="26" rx="8" class="hi-fill hi-line" stroke-width="2"/>
</svg>

In alto, tre fonti diverse (un servizio applicativo, il kernel, un login SSH); al centro il journal, dove tutto confluisce e viene indicizzato (il pallino giallo); in basso, `journalctl` che interroga quell'indice e ti restituisce solo quello che hai chiesto.

## I log di un servizio specifico: -u

Il filtro che userai più spesso è per unit, con `-u` (o `--unit`):

```
journalctl -u nginx
```

Questo mostra tutta la storia dei log di quel servizio, dal meno recente al più recente. Su una macchina che gira da mesi può essere molto lungo, quindi quasi sempre lo si combina con altri filtri.

## Seguire i log in tempo reale: -f

Esattamente come `tail -f` per un file di testo, `-f` segue il journal in tempo reale e mostra le righe nuove non appena vengono scritte:

```
journalctl -u nginx -f
```

È il comando che lancio quando sto riavviando un servizio in un altro terminale e voglio vedere subito se va in errore, senza dover rilanciare `journalctl` ogni volta.

## Le righe più recenti: -n e --since

Se non ti serve la storia completa ma solo cosa è successo di recente, `-n` limita il numero di righe (come `tail -n`):

```
journalctl -u nginx -n 50
```

Più comodo, per capire "cosa è successo nell'ultima ora" o "da quando ho riavviato il server", è filtrare per tempo con `--since` e `--until`:

```
journalctl --since "1 hour ago"
journalctl --since "2026-12-07 09:00:00" --until "2026-12-07 09:30:00"
journalctl -u nginx --since today
```

journalctl capisce sia espressioni relative ("1 hour ago", "yesterday", "today") sia date precise. Combinato con `-u`, è il modo più rapido per isolare esattamente la finestra temporale in cui è successo il problema, senza scrollare pagine di log irrilevanti.

## Solo gli errori: -p

Ogni riga del journal ha una priorità, lo stesso schema di livelli di `syslog`: da `emerg` (0) a `debug` (7), passando per `err` (3) e `warning` (4). Con `-p` puoi filtrare per mostrare solo quel livello e tutti quelli più gravi:

```
journalctl -u nginx -p err
```

Questo mostra solo errori e livelli più critici (`crit`, `alert`, `emerg`), tagliando via tutto il rumore informativo. Utile quando un servizio scrive tantissimo in log normalmente e vuoi solo capire se qualcosa è davvero andato storto.

## I log del boot corrente: -b

A volte il problema non riguarda un servizio specifico ma l'avvio della macchina stessa — un disco che non monta, un modulo del kernel che non carica. `-b` mostra i log del boot corrente:

```
journalctl -b
```

Puoi anche guardare un boot precedente, utile dopo un riavvio imprevisto per capire cosa è successo prima dello spegnimento:

```
journalctl --list-boots
journalctl -b -1
```

`--list-boots` elenca i boot disponibili con un indice (0 è quello corrente, -1 il precedente, e così via), che poi passi a `-b`.

## Output leggibile: senza troncamenti e in formati diversi

Di default journalctl tronca le righe troppo lunghe alla larghezza del terminale. Se un messaggio di errore viene tagliato a metà, `--no-pager` insieme a un terminale largo aiuta, ma la soluzione più robusta è:

```
journalctl -u nginx --no-pager -o short-iso
```

`-o` cambia il formato di output. Oltre a `short-iso` (timestamp in formato ISO, comodo per confrontare orari con altri sistemi), c'è `json` — utile se vuoi passare i log a un altro programma o script:

```
journalctl -u nginx -n 20 -o json-pretty
```

## Combinare i filtri

I filtri si combinano tra loro senza problemi, e questo è dove journalctl diventa davvero utile rispetto a scorrere file di testo a mano:

```
journalctl -u nginx -p err --since "2026-12-06" -f
```

Questo comando segue in tempo reale (`-f`) solo gli errori (`-p err`) del servizio nginx (`-u nginx`), a partire da ieri (`--since`). È il tipo di comando che scrivi una volta, salvi in una nota, e riusi ogni volta che quel servizio fa i capricci.

## Lo spazio occupato dal journal

Il journal non cresce all'infinito per default, ma su alcune distribuzioni il limite configurato può essere più generoso di quanto vorresti su un disco piccolo. Per vedere quanto spazio occupa:

```
journalctl --disk-usage
```

Per ridurlo, puoi limitarlo per dimensione o per tempo:

```
sudo journalctl --vacuum-size=200M
sudo journalctl --vacuum-time=2weeks
```

Il primo comando cancella i log più vecchi finché il journal non scende sotto i 200 MB indicati; il secondo cancella tutto ciò che è più vecchio di due settimane. Se vuoi che il limite sia permanente e non solo una pulizia una tantum, va impostato in `/etc/systemd/journald.conf` con `SystemMaxUse=200M`, seguito da un `sudo systemctl restart systemd-journald`.

## In sintesi

journalctl non è un comando in più da imparare a memoria: è lo strumento che sostituisce il `grep` disperato su `/var/log` quando un servizio fa i capricci. I filtri che userai il 90% delle volte sono `-u` per il servizio, `-f` per seguirlo in tempo reale, `--since`/`--until` per la finestra temporale e `-p err` per saltare il rumore. Impara a combinarli in una riga sola, e la prossima volta che un servizio non riparte dopo un deploy saprai esattamente dove guardare, invece di rilanciare `systemctl status` cinque volte di fila sperando che la riga giusta non sia stata tagliata.
