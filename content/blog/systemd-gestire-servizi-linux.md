---
title: "systemd: guida pratica per gestire i servizi su Linux"
date: 2026-11-30
description: "Come usare systemctl per avviare, fermare e abilitare i servizi al boot, leggere i log con journalctl e scrivere un file .service per un tuo script, senza magie."
tags: ["Guide", "Linux"]
translationKey: "systemd-services-guide"
---

Ogni volta che scrivi `sudo systemctl restart nginx` o controlli se MySQL è su con `systemctl status mysql`, stai parlando con **systemd**. È il sistema che su quasi ogni distribuzione Linux moderna (Debian, Ubuntu, Fedora, AlmaLinux, Rocky...) si occupa di avviare, fermare, riavviare e tenere d'occhio tutti i servizi della macchina. Lo usiamo tutti i giorni quasi in automatico, ma capire davvero come funziona cambia le cose quando un servizio non parte e devi scoprire perché, magari con un cliente che aspetta.

## Cos'è systemd, in due parole

systemd è il primo processo che parte quando si accende il server (ha sempre PID 1) ed è responsabile di avviare tutto il resto: la rete, i filesystem, e ovviamente i servizi come Apache, MySQL, PHP-FPM o un tuo script custom. Ogni cosa che systemd gestisce si chiama **unit**: un servizio è una unit di tipo `.service`, ma esistono anche unit di tipo `.timer` (per gli schedulati, un po' come cron), `.socket`, `.mount` e altre. In questa guida ci concentriamo sulle `.service`, quelle che userai il 90% delle volte.

Le unit vivono come file di testo in `/etc/systemd/system/` (quelle create da te o dai pacchetti installati) o `/lib/systemd/system/` (quelle di sistema). Nessuna magia: sono semplici file di configurazione che puoi leggere e modificare.

## I comandi che userai quasi ogni giorno

Il comando principale è `systemctl`, e le operazioni di base sono poche e sempre le stesse:

```
sudo systemctl status nginx     # stato attuale, ultimi log, PID
sudo systemctl start nginx      # avvia
sudo systemctl stop nginx       # ferma
sudo systemctl restart nginx    # ferma e riavvia (interrompe le connessioni attive)
sudo systemctl reload nginx     # ricarica la configurazione senza interrompere le connessioni
```

La differenza tra `restart` e `reload` conta più di quanto sembri: su un server con traffico reale, un `reload` di Nginx o PHP-FPM dopo aver cambiato una configurazione evita di interrompere le richieste in corso, mentre un `restart` le chiude di colpo. Non tutti i servizi supportano `reload` (dipende da come è scritta la loro unit), ma quando è disponibile è quasi sempre la scelta giusta per una modifica di configurazione.

### Abilitare un servizio al boot

Un errore comune è pensare che `start` ed `enable` siano la stessa cosa. Non lo sono, e sono due interruttori indipendenti:

- `start` / `stop` agiscono sullo stato **attuale** del servizio (è in esecuzione adesso o no)
- `enable` / `disable` decidono se il servizio deve partire **automaticamente al prossimo riavvio del server**

Puoi avere un servizio avviato ma non abilitato (si ferma al prossimo reboot e non ripartirà da solo), oppure abilitato ma non avviato (partirà al prossimo riavvio, ma per ora è spento). Per fare entrambe le cose in un colpo, quando installi un nuovo servizio:

```
sudo systemctl enable --now nginx
```

<svg class="hi-diagram" width="300" height="250" viewBox="0 0 300 250" fill="none" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="280" height="50" rx="14" class="hi-fill hi-line" stroke-width="2"/>
  <rect x="25" y="26" width="100" height="8" rx="4" class="hi-bar"/>
  <rect x="25" y="38" width="70" height="8" rx="4" class="hi-bar"/>

  <line x1="150" y1="60" x2="150" y2="80" class="hi-muted-stroke" stroke-width="2"/>

  <rect x="10" y="82" width="280" height="55" rx="14" class="hi-fill hi-ink-stroke" stroke-width="2.5"/>
  <circle cx="30" cy="100" r="4" class="hi-accent-dot"/>
  <rect x="25" y="100" width="160" height="8" rx="4" class="hi-bar"/>
  <rect x="25" y="114" width="120" height="8" rx="4" class="hi-bar"/>

  <line x1="150" y1="137" x2="150" y2="157" class="hi-muted-stroke" stroke-width="2"/>

  <rect x="10" y="159" width="280" height="50" rx="14" class="hi-fill hi-line" stroke-width="2"/>
  <rect x="25" y="175" width="90" height="8" rx="4" class="hi-bar"/>
  <rect x="25" y="187" width="60" height="8" rx="4" class="hi-bar"/>

  <path d="M278 185 C 298 160, 298 115, 278 107" class="hi-muted-stroke" stroke-width="2" fill="none" stroke-linecap="round"/>
</svg>

In alto, il servizio **abilitato al boot** (`enable`), pronto a partire da solo al prossimo riavvio. Al centro, in evidenza, lo stato **attivo** (`active (running)`): è lì che vuoi che un servizio passi la maggior parte del tempo. In basso, il servizio **inattivo o in errore** (`stop`, oppure un crash): la linea curva a destra rappresenta il riavvio automatico che systemd può fare da solo se nella unit hai impostato `Restart=on-failure`, riportando il servizio in stato attivo senza che tu debba intervenire.

## Leggere i log con journalctl

systemd raccoglie i log di tutti i servizi che gestisce in un registro centrale, consultabile con `journalctl`. È uno degli strumenti più utili e meno usati da chi inizia:

```
journalctl -u nginx              # tutti i log del servizio nginx
journalctl -u nginx -f           # segui i log in tempo reale, come tail -f
journalctl -u nginx -n 50        # solo le ultime 50 righe
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx -p err       # solo errori (priorità "err" o più grave)
```

Il vantaggio rispetto a cercare i log sparsi nei vari file sotto `/var/log/` è che `journalctl` li tiene tutti insieme, con timestamp uniformi e filtri pronti all'uso. Se un servizio è appena crashato, `journalctl -u nomeservizio -n 50 --no-pager` è spesso la prima cosa da lanciare, prima ancora di aprire un editor.

## Creare un tuo servizio personalizzato

Il caso in cui systemd diventa davvero utile è quando hai un tuo script o una tua applicazione (un worker Python, un piccolo server Node, uno script di sincronizzazione) che deve girare sempre, riavviarsi da solo se crasha, e partire automaticamente al boot del server. Invece di lanciarlo a mano dentro una sessione tmux che poi lasci aperta (soluzione fragile: basta un riavvio e devi ricordarti di rilanciarlo), gli crei una unit dedicata.

Crea un file in `/etc/systemd/system/mioworker.service`:

```ini
[Unit]
Description=Il mio worker di sincronizzazione
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/mioworker
ExecStart=/usr/bin/python3 /opt/mioworker/worker.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Qualche nota su questi campi, perché sono quelli che userai sempre:

- **`After=network.target`** — aspetta che la rete sia pronta prima di partire (utile se il tuo script fa chiamate HTTP o si connette a un database)
- **`User=www-data`** — fa girare il processo con un utente non privilegiato invece di root, buona norma di sicurezza
- **`ExecStart`** — il comando effettivo, sempre con **percorso assoluto** sia per l'eseguibile che per lo script
- **`Restart=on-failure`** / **`RestartSec=5`** — se il processo crasha, systemd lo rilancia da solo dopo 5 secondi, invece di lasciarlo morto finché non te ne accorgi
- **`WantedBy=multi-user.target`** — lo rende disponibile per l'abilitazione al boot nel normale avvio multiutente del server

Dopo aver creato o modificato il file, systemd non lo rilegge automaticamente: devi dirglielo esplicitamente, poi avviare e abilitare il servizio:

```
sudo systemctl daemon-reload
sudo systemctl enable --now mioworker
```

`daemon-reload` è il passaggio che si scorda più spesso: se modifichi una unit e ti scervelli perché i cambiamenti non hanno effetto, è quasi sempre perché hai saltato questo comando.

## Un servizio che non parte: come diagnosticare

Quando `systemctl start` fallisce o un servizio va in `failed`, il procedimento è sempre lo stesso:

1. `systemctl status mioworker` — ti dice subito se è un problema di permessi, un path sbagliato, o un errore nel comando (il codice di uscita del processo è spesso già una indicazione chiara)
2. `journalctl -u mioworker -n 50 --no-pager` — l'output reale dello script, che quasi sempre contiene l'errore vero (un'eccezione Python, una porta già occupata, un file di configurazione mancante)
3. Controlla i percorsi nella unit: `ExecStart`, `WorkingDirectory` e `User` devono avere senso insieme — un errore frequente è un `User` che non ha i permessi di lettura sulla cartella indicata in `WorkingDirectory`

Nella quasi totalità dei casi il problema non è systemd in sé, ma qualcosa nello script o nei permessi che il log del servizio mostra chiaramente.

## systemd timer o cron?

Se hai bisogno di eseguire qualcosa una volta al giorno o ogni ora, [cron](/come-funziona-cron/) resta spesso la scelta più semplice e immediata: una riga in crontab, fatto. systemd offre un'alternativa con le unit `.timer`, più verbose da configurare ma con qualche vantaggio concreto: log centralizzati in `journalctl`, possibilità di far dipendere il timer da altri servizi, e gestione più robusta di cosa succede se il server era spento nell'orario previsto. Per uno script ricorrente semplice, cron va benissimo; per qualcosa integrato con il resto dei servizi di un'infrastruttura, vale la pena guardare ai timer.

## In sintesi

systemd non è un dettaglio nascosto del sistema operativo: è lo strumento con cui, ogni giorno, decidi se un servizio è su o giù, se riparte da solo al boot, e dove va a finire il suo output. Imparare `systemctl status/start/enable` e `journalctl -u` ti copre la maggior parte dei casi d'uso quotidiani; saper scrivere una unit `.service` per i tuoi script ti permette di smettere di lanciare processi a mano in una sessione di terminale che prima o poi si chiuderà, lasciandoti senza il servizio e senza nemmeno saperlo.
