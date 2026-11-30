---
title: "systemd: a practical guide to managing services on Linux"
date: 2026-11-30
description: "How to use systemctl to start, stop and enable services at boot, read logs with journalctl, and write a .service file for your own scripts, no magic involved."
tags: ["Guides", "Linux"]
translationKey: "systemd-services-guide"
---

Every time you type `sudo systemctl restart nginx` or check whether MySQL is up with `systemctl status mysql`, you're talking to **systemd**. It's the system that, on pretty much every modern Linux distribution (Debian, Ubuntu, Fedora, AlmaLinux, Rocky...), starts, stops, restarts and keeps an eye on every service running on the machine. We use it almost on autopilot every day, but actually understanding how it works makes a real difference when a service won't start and you need to figure out why, maybe with a client waiting on the other end.

## What systemd is, in a nutshell

systemd is the first process that starts when the server boots (it always gets PID 1), and it's responsible for bringing up everything else: networking, filesystems, and of course services like Apache, MySQL, PHP-FPM or your own custom script. Everything systemd manages is called a **unit**: a service is a `.service` unit, but there are also `.timer` units (for scheduled jobs, somewhat like cron), `.socket`, `.mount` and others. This guide focuses on `.service` units, the ones you'll use 90% of the time.

Units live as plain text files in `/etc/systemd/system/` (the ones you create yourself or that come from installed packages) or `/lib/systemd/system/` (the system ones). No magic here: they're just configuration files you can read and edit.

## The commands you'll use almost every day

The main command is `systemctl`, and the basic operations are few and always the same:

```
sudo systemctl status nginx     # current status, latest logs, PID
sudo systemctl start nginx      # start it
sudo systemctl stop nginx       # stop it
sudo systemctl restart nginx    # stop and start again (drops active connections)
sudo systemctl reload nginx     # reload the config without dropping connections
```

The difference between `restart` and `reload` matters more than it seems: on a server with real traffic, a `reload` of Nginx or PHP-FPM after a config change avoids interrupting in-flight requests, while a `restart` cuts them off immediately. Not every service supports `reload` (it depends on how its unit is written), but when it's available it's almost always the right choice for a configuration change.

### Enabling a service at boot

A common mistake is thinking `start` and `enable` are the same thing. They're not — they're two independent switches:

- `start` / `stop` act on the service's **current** state (is it running right now or not)
- `enable` / `disable` decide whether the service should start **automatically the next time the server reboots**

You can have a service that's started but not enabled (it stops on the next reboot and won't come back on its own), or enabled but not started (it'll start on the next reboot, but for now it's off). To do both at once, when you install a new service:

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

At the top, the service **enabled at boot** (`enable`), ready to start on its own at the next reboot. In the middle, highlighted, the **active** state (`active (running)`): that's where you want a service to spend most of its time. At the bottom, the service **inactive or in error** (`stop`, or a crash): the curved line on the right represents the automatic restart systemd can perform on its own if you set `Restart=on-failure` in the unit, bringing the service back to the active state without you having to step in.

## Reading logs with journalctl

systemd collects the logs of every service it manages into a central journal, which you query with `journalctl`. It's one of the most useful and most underused tools for people just getting started:

```
journalctl -u nginx              # all logs for the nginx service
journalctl -u nginx -f           # follow logs in real time, like tail -f
journalctl -u nginx -n 50        # just the last 50 lines
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx -p err       # only errors (priority "err" or worse)
```

The advantage over hunting through scattered files under `/var/log/` is that `journalctl` keeps everything together, with consistent timestamps and filters ready to use. If a service just crashed, `journalctl -u servicename -n 50 --no-pager` is often the first thing to run, even before opening an editor.

## Creating your own service

systemd really earns its keep when you have your own script or application (a Python worker, a small Node server, a sync script) that needs to run permanently, restart itself if it crashes, and start automatically when the server boots. Instead of launching it by hand inside a tmux session you then leave open (a fragile setup: one reboot and you have to remember to relaunch it), you give it a proper unit of its own.

Create a file at `/etc/systemd/system/myworker.service`:

```ini
[Unit]
Description=My sync worker
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/myworker
ExecStart=/usr/bin/python3 /opt/myworker/worker.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

A few notes on these fields, because you'll use them every time:

- **`After=network.target`** — waits for networking to be ready before starting (useful if your script makes HTTP calls or connects to a database)
- **`User=www-data`** — runs the process as an unprivileged user instead of root, good security practice
- **`ExecStart`** — the actual command, always with an **absolute path** for both the executable and the script
- **`Restart=on-failure`** / **`RestartSec=5`** — if the process crashes, systemd relaunches it on its own after 5 seconds, instead of leaving it dead until you notice
- **`WantedBy=multi-user.target`** — makes it eligible for enabling at boot in the server's normal multi-user startup

After creating or editing the file, systemd won't pick it up automatically: you have to tell it explicitly, then start and enable the service:

```
sudo systemctl daemon-reload
sudo systemctl enable --now myworker
```

`daemon-reload` is the step people forget most often: if you edit a unit and can't figure out why your changes have no effect, it's almost always because you skipped this command.

## A service that won't start: how to diagnose it

When `systemctl start` fails or a service ends up in `failed`, the process is always the same:

1. `systemctl status myworker` — immediately tells you if it's a permissions issue, a wrong path, or an error in the command (the process's exit code is often a clear indication on its own)
2. `journalctl -u myworker -n 50 --no-pager` — the script's actual output, which almost always contains the real error (a Python exception, a port already in use, a missing config file)
3. Check the paths in the unit: `ExecStart`, `WorkingDirectory` and `User` need to make sense together — a frequent mistake is a `User` that doesn't have read permission on the folder listed in `WorkingDirectory`

In the vast majority of cases the problem isn't systemd itself, but something in the script or the permissions, which the service's log makes clear.

## systemd timer or cron?

If you need to run something once a day or once an hour, [cron](/en/cron-jobs-linux-guide/) is still often the simplest and quickest choice: one line in crontab, done. systemd offers an alternative with `.timer` units, more verbose to set up but with a few real advantages: centralized logs in `journalctl`, the ability to make a timer depend on other services, and more robust handling of what happens if the server was off at the scheduled time. For a simple recurring script, cron works fine; for something that needs to integrate with the rest of an infrastructure's services, timers are worth a look.

## Wrapping up

systemd isn't some hidden detail of the operating system: it's the tool you use every day to decide whether a service is up or down, whether it comes back on its own at boot, and where its output ends up. Learning `systemctl status/start/enable` and `journalctl -u` covers most of your day-to-day cases; knowing how to write a `.service` unit for your own scripts means you can stop launching processes by hand in a terminal session that will eventually close, leaving you without the service and without even knowing it.
