---
title: "journalctl: a practical guide to reading systemd logs"
date: 2026-12-07
description: "How to use journalctl to find the right error among thousands of log lines: filtering by service, time and priority, following logs live, and managing disk usage."
tags: ["Guides", "Linux"]
translationKey: "journalctl-read-systemd-logs"
---

A service won't start, or it starts and then dies on its own after a few seconds. The reflex move is `systemctl status servicename`, which gives you the process status and a couple of log lines. Useful, but often not enough: the real error happened a few lines earlier, or scrolled off the screen because the service tried to restart ten times in a row. That's when you need **journalctl**, the tool that reads systemd's journal — the centralized log where (almost) everything that happens on the machine ends up.

If you're running systemd (and if you're on a recent Debian, Ubuntu, Fedora, AlmaLinux or Rocky box, you are), journalctl is already installed, no package to add. The problem isn't installing it, it's knowing how to query it without drowning in endless output.

## What the journal is, in short

systemd doesn't just start and stop services: it also collects everything they write to stdout/stderr, plus kernel messages and authentication events, and writes it all into an indexed binary format called the journal. "Indexed binary" is the interesting part: unlike the old plain-text files in `/var/log/*.log`, the journal can be queried by field — service, priority, time range, user — without writing `grep` and hoping the timestamp format is the right one.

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

At the top, three different sources (an application service, the kernel, an SSH login); in the middle, the journal, where everything flows in and gets indexed (the yellow dot); at the bottom, `journalctl` querying that index and handing back only what you asked for.

## Logs for a specific service: -u

The filter you'll use the most is by unit, with `-u` (or `--unit`):

```
journalctl -u nginx
```

This shows the full history of that service's logs, oldest first. On a machine that's been running for months this can be very long, so it's almost always combined with other filters.

## Following logs live: -f

Just like `tail -f` for a text file, `-f` follows the journal in real time and prints new lines as soon as they're written:

```
journalctl -u nginx -f
```

This is the command I run when I'm restarting a service in another terminal and want to see immediately whether it errors out, without having to relaunch journalctl every time.

## The most recent lines: -n and --since

If you don't need the full history and just want to know what happened recently, `-n` limits the number of lines (like `tail -n`):

```
journalctl -u nginx -n 50
```

More useful, to understand "what happened in the last hour" or "since I restarted the server," is filtering by time with `--since` and `--until`:

```
journalctl --since "1 hour ago"
journalctl --since "2026-12-07 09:00:00" --until "2026-12-07 09:30:00"
journalctl -u nginx --since today
```

journalctl understands both relative expressions ("1 hour ago", "yesterday", "today") and exact dates. Combined with `-u`, it's the fastest way to isolate exactly the time window where the problem happened, without scrolling through pages of irrelevant logs.

## Only the errors: -p

Every line in the journal has a priority, the same level scheme as `syslog`: from `emerg` (0) to `debug` (7), passing through `err` (3) and `warning` (4). With `-p` you can filter to show only that level and everything more severe:

```
journalctl -u nginx -p err
```

This shows only errors and anything more critical (`crit`, `alert`, `emerg`), cutting out all the informational noise. Handy when a service normally logs a lot and you just want to know if something actually went wrong.

## Logs for the current boot: -b

Sometimes the problem isn't a specific service but the machine's boot itself — a disk that won't mount, a kernel module that fails to load. `-b` shows logs for the current boot:

```
journalctl -b
```

You can also look at a previous boot, handy after an unexpected reboot to figure out what happened right before the shutdown:

```
journalctl --list-boots
journalctl -b -1
```

`--list-boots` lists the available boots with an index (0 is the current one, -1 the previous one, and so on), which you then pass to `-b`.

## Readable output: no truncation, and different formats

By default journalctl truncates lines that are too long for the terminal width. If an error message gets cut in half, `--no-pager` with a wide terminal helps, but the more robust fix is:

```
journalctl -u nginx --no-pager -o short-iso
```

`-o` changes the output format. Besides `short-iso` (ISO-formatted timestamps, handy for comparing times across systems), there's `json` — useful if you want to feed the logs into another program or script:

```
journalctl -u nginx -n 20 -o json-pretty
```

## Combining filters

The filters combine freely, and this is where journalctl really pays off compared to scrolling through plain-text files by hand:

```
journalctl -u nginx -p err --since "2026-12-06" -f
```

This command follows live (`-f`) only the errors (`-p err`) of the nginx service (`-u nginx`), starting from yesterday (`--since`). It's the kind of command you write once, save in a note, and reuse every time that service acts up.

## Disk space used by the journal

The journal doesn't grow forever by default, but on some distributions the configured limit can be more generous than you'd want on a small disk. To check how much space it's using:

```
journalctl --disk-usage
```

To trim it down, you can cap it by size or by time:

```
sudo journalctl --vacuum-size=200M
sudo journalctl --vacuum-time=2weeks
```

The first command deletes the oldest logs until the journal drops below the 200 MB you specified; the second deletes anything older than two weeks. If you want the limit to be permanent rather than a one-off cleanup, set it in `/etc/systemd/journald.conf` with `SystemMaxUse=200M`, followed by `sudo systemctl restart systemd-journald`.

## Wrapping up

journalctl isn't just another command to memorize: it's the tool that replaces the desperate `grep` over `/var/log` when a service misbehaves. The filters you'll use 90% of the time are `-u` for the service, `-f` to follow it live, `--since`/`--until` for the time window, and `-p err` to skip the noise. Learn to combine them into a single line, and the next time a service fails to come back up after a deploy, you'll know exactly where to look instead of running `systemctl status` five times in a row hoping the right line wasn't cut off.
