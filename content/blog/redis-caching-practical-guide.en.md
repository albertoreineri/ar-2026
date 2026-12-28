---
title: "Redis: A Practical Guide to In-Memory Caching"
date: 2026-12-28
description: "What Redis is, how it works as an in-memory cache, when it's actually worth putting in front of a WordPress site or a web app, and how to install and use it in practice."
tags: ["Guides", "Linux"]
translationKey: "redis-caching-guide"
---

When a site or web app slows down, the first suspect is almost always the same: the database. Every page that runs three, four, ten queries to render, multiplied by hundreds of visits a minute, quickly becomes the real bottleneck — long before the server's CPU or RAM.

**Redis** is one of the most effective tools for fixing this, but also one of the most misunderstood: some people install it thinking it'll fix everything on its own, others avoid it because "it sounds complicated." Let's look at what it actually is, when it's worth using, and how to set it up in practice.

## What Redis is, in two sentences

Redis is an **in-memory key-value store**: instead of reading and writing data from disk the way MySQL or PostgreSQL do, it keeps everything in RAM. That makes it orders of magnitude faster for simple operations (read/write a value given a key), at the cost of being designed for data you can afford to lose or easily regenerate — it's not meant to replace your primary database.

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

On top, without caching: the client asks the app for a page, and to render it the app always has to query the database — every single time. Below, with Redis: the app asks Redis first (the box with the accent dot, the point where it's decided whether the request will be fast or slow). Only if Redis doesn't have the answer ready (a cache miss) does the app fall through to the database, store the result in Redis, and return it — next time it'll already be sitting in memory.

This pattern is called **cache-aside** (or lazy loading), and it's the most common way to use Redis: it doesn't replace the database, it sits in front of it to absorb repeated reads.

## Installing on Ubuntu/Debian

```
sudo apt update
sudo apt install redis-server
```

Out of the box, Redis is already set up to run as a service managed by `systemd` (if you're not familiar with `systemctl`, I cover it in the [systemd guide](/en/systemd-services-guide/)):

```
sudo systemctl enable --now redis-server
sudo systemctl status redis-server
```

Check that it's responding with `redis-cli`, the command-line client included in the package:

```
redis-cli ping
```

If it replies `PONG`, Redis is up and working.

## Trying it from the command line

Before wiring it into any application, it's worth getting familiar with the basic operations directly from `redis-cli`'s interactive shell:

```
127.0.0.1:6379> SET greeting "hello world"
OK
127.0.0.1:6379> GET greeting
"hello world"
127.0.0.1:6379> EXPIRE greeting 60
(integer) 1
127.0.0.1:6379> TTL greeting
(integer) 57
```

`SET` and `GET` are the most basic operations: write and read a value tied to a key. `EXPIRE` is what makes Redis useful as a cache: it sets a time to live (TTL), after which the key disappears on its own, no manual deletion needed. `TTL` tells you how many seconds are left before it expires.

To check how much memory Redis is actually using at a given moment:

```
redis-cli info memory | grep used_memory_human
```

## Using it as a cache for WordPress

The most common use case for anyone running WordPress sites is using Redis as an **object cache**, replacing WordPress's default transient cache — which, ironically, is stored in the database itself, defeating the point if the goal is to reduce load on the database.

The easiest way is installing a plugin like **Redis Object Cache**, which writes the `object-cache.php` file into the `wp-content` folder (a so-called "drop-in," a file WordPress automatically loads if it's present). In `wp-config.php`, just add this before the `/* That's all, stop editing! */` line:

```php
define('WP_REDIS_HOST', '127.0.0.1');
define('WP_REDIS_PORT', 6379);
define('WP_CACHE', true);
```

After activating the plugin, its status screen should show "Connected" along with a hit/miss counter that grows with every request. From that point on, repeated queries (menus, options, WordPress objects loaded constantly) get served from Redis instead of hitting the database on every single request — it's often the single change with the best effort-to-payoff ratio if you've already gone through the basic [performance tips](/sito-wordpress-lento-ecco-come-aumentare-le-performance/) (article in Italian) and the site is still slow under load.

## The cache-aside pattern in code

If you're writing your own PHP application (not WordPress), the pattern is the same one shown in the diagram: check the cache first, and only query the database and store the result for next time if it's missing.

```php
$redis = new Redis();
$redis->connect('127.0.0.1', 6379);

function getUser($id, $redis, $pdo) {
    $key = "user:$id";
    $cached = $redis->get($key);

    if ($cached !== false) {
        return json_decode($cached, true);
    }

    $stmt = $pdo->prepare('SELECT * FROM users WHERE id = ?');
    $stmt->execute([$id]);
    $user = $stmt->fetch();

    $redis->setex($key, 300, json_encode($user));

    return $user;
}
```

`setex` is simply `set` with a TTL in a single command (here, 300 seconds). The key decision is picking a TTL that matches how often that data actually changes: too short and the cache barely helps, too long and you risk serving stale data after an update.

## Persistence: Redis isn't a database like the others

By default, Redis keeps everything in RAM and periodically saves a snapshot to disk (an RDB file), but it isn't designed to offer the strong guarantees of a relational database. If the process restarts between one snapshot and the next, you lose the most recent writes.

For use as a cache, that's not actually a problem: in the worst case, a few keys vanish and get regenerated on the next cache miss, exactly as the cache-aside pattern expects. If you need Redis for data you genuinely can't afford to lose (message queues, critical sessions), there's an **AOF** mode (Append Only File, which logs every write to disk) — but that's a deliberate extra step to weigh, not the default.

## Security: don't expose Redis to the internet

By default, Redis has neither authentication nor encryption, and listens on all interfaces unless configured otherwise — a dangerous combination if port 6379 ends up exposed publicly: anyone who finds it can read and write data, or in the worst case use it as a foothold to compromise the server.

Two minimal safeguards in `/etc/redis/redis.conf`:

```
bind 127.0.0.1 -::1
requirepass "a-long-random-password"
```

`bind` restricts Redis to responding only to local connections (the typical case: the app and Redis running on the same server). `requirepass` adds a password regardless, as a useful second line of defense. After editing the configuration:

```
sudo systemctl restart redis-server
```

If for some reason Redis needs to be reachable from another server (say, a multi-machine setup), it's still better to keep it behind a firewall that only allows connections from the application's IP — I cover that in the [UFW guide](/en/ufw-firewall-guide-ubuntu/).

## When you DON'T need Redis

It's worth saying clearly: on a site with a few hundred visits a day and decent hosting, Redis probably won't change anything you'd actually notice, and it adds one more service you have to keep updated and monitor. It's worth introducing once you've actually verified, with tools like `htop` or the database's slow query log, that repeated queries really are the bottleneck — not as a first move "because every fast site uses Redis."

## Wrapping up

Redis isn't magic: it's a key-value map kept in RAM, extremely fast for repeated reads, and designed for data you can regenerate on demand. There's really just one pattern to remember, cache-aside: check Redis, fall through to the database and store the result with a sensible TTL if it's missing. Whether you use it through a WordPress plugin or hand-roll it in a PHP app, the principle doesn't change — and with `bind` and `requirepass` configured correctly, it stays secure too.
