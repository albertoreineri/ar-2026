---
title: "Nginx as a Reverse Proxy: A Practical Guide"
date: 2026-12-14
description: "How to use Nginx as a reverse proxy to run multiple applications on a single server: configuration, headers to pass through, HTTPS with Let's Encrypt, and WebSocket."
tags: ["Guides", "Linux"]
translationKey: "nginx-reverse-proxy"
---

Sooner or later, a single server ends up needing to host more than one application: the main site, a Node.js app, an internal dashboard, maybe an API written in a different language. They all want to answer on port 80/443, but a port can only be claimed by one process at a time.

The standard fix is to put **Nginx** in front of everything as a **reverse proxy**: a single entry point that receives requests and routes them to the right application, based on domain or path. Let's go through how to set it up properly, and the mistakes that trip people up most often.

## Reverse proxy, in two sentences

A regular proxy (forward proxy) sits in front of the client and hides who is making the request. A **reverse proxy** does the opposite: it sits in front of the server and hides which application is actually answering. The client only ever talks to Nginx, which then forwards the request to the right service and relays the response back, without the client ever knowing what's happening behind the scenes.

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

The circle in the top left is the client, the dark box in the middle is Nginx (with the accent dot because it's the piece making the routing decisions), and the three boxes at the bottom are the real applications running on the same server on different ports — each one unaware the others even exist.

The practical upside of this setup is concrete:

- **One domain, many apps**: you can run `app.yoursite.com` on one internal port and `api.yoursite.com` on another, while from the outside they look like two separate sites with clean URLs.
- **Centralized HTTPS**: Nginx handles the SSL certificate, and the apps behind it can happily speak plain HTTP over the internal network.
- **One place to secure**: rate limiting, security headers, and access logs get configured once, not inside every single application.

## The minimal config block

On Debian/Ubuntu, Nginx configurations typically live in `/etc/nginx/sites-available/`, with a symlink inside `/etc/nginx/sites-enabled/` to activate them. Say you have a Node.js app running locally on port 3000, and you want to expose it at `app.yourdomain.com`:

```nginx
server {
    listen 80;
    server_name app.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The key directive is `proxy_pass`: it tells Nginx where to forward the request. Everything else in the `location` block exists to pass along information that would otherwise get lost.

## Why those headers are mandatory, not optional

This is the part almost everyone skips the first time around, and then spends hours figuring out why the app behind the proxy is behaving strangely.

When Nginx forwards a request, as far as the application is concerned, the request is coming from **Nginx itself**, not the original client. Without the right headers, the app sees every request arriving from `127.0.0.1` with the wrong host, which has very real consequences:

- **`Host $host`**: without this header, the application no longer knows which domain it's actually responding for — a serious problem if it generates absolute links or does redirects.
- **`X-Real-IP` and `X-Forwarded-For`**: without these, the app's logs will always show Nginx's internal IP. If you do IP-based rate limiting or banning at the application level (think of Fail2ban reading a web app's logs), that becomes useless — every request looks like it's coming from the same address.
- **`X-Forwarded-Proto`**: tells the app whether the original request was HTTP or HTTPS. Many frameworks use this header to decide whether to generate links with `https://` or not — leaving it out is a classic cause of mixed-content warnings or redirect loops once you add HTTPS later on.

## Adding HTTPS with Let's Encrypt

If you've already gone through the [Let's Encrypt and Certbot guide](/en/lets-encrypt-certbot-free-ssl-certificates/), the process here is identical: Certbot finds your Nginx `server` blocks on its own and edits the configuration for you.

```
sudo certbot --nginx -d app.yourdomain.com
```

The result is that Certbot adds a `listen 443 ssl` block with the paths to the certificates, and usually sets up an automatic redirect from HTTP to HTTPS as well. The `proxy_pass` directive and the headers covered above stay exactly the same: Nginx keeps talking plain HTTP to the app behind it — only the client-facing side becomes encrypted.

## Multiple applications on the same server

The most common use case is having several `server` blocks, one per domain or subdomain, each pointing to a different port:

```nginx
server {
    listen 443 ssl;
    server_name app.yourdomain.com;
    # ... SSL certificates ...

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 443 ssl;
    server_name api.yourdomain.com;
    # ... SSL certificates ...

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Nginx uses the `Host` header of the incoming request to figure out which `server` block should handle it (it's the same technique, **SNI**, that lets you serve multiple SSL certificates from a single IP). Each application stays isolated on its own internal port, without even knowing the others exist.

You can also route by **path** instead of by domain, which is handy if you want to keep everything under a single domain:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:4000/;
}

location / {
    proxy_pass http://127.0.0.1:3000;
}
```

Watch out for the trailing slash in `proxy_pass`: with the slash (`http://127.0.0.1:4000/`), Nginx strips the `/api/` prefix before forwarding the request; without it, the prefix stays intact. It's one of the most frequent sources of confusion when something returns a 404 "for no reason."

## The special case of WebSocket

If the app behind the proxy uses WebSocket (real-time chat, push notifications, live-reload tooling during development), the basic configuration isn't enough: by default Nginx closes connections that stay open too long, and that's exactly what a WebSocket connection does.

You need to add two headers that handle the protocol upgrade:

```nginx
location /socket/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

`proxy_http_version 1.1` is needed because protocol upgrades don't exist in HTTP/1.0 (Nginx's historical default toward backends), while the `Upgrade` and `Connection` headers are what explicitly say "this isn't a normal request, keep it open."

## Checking and reloading the configuration

One last thing that saves you from unnecessary downtime: never blindly restart Nginx after a change. Test the syntax first:

```
sudo nginx -t
```

If the test passes, reload the configuration without dropping active connections:

```
sudo systemctl reload nginx
```

`reload` makes Nginx re-read the configuration and apply it to new connections, while connections already open keep being served under the previous configuration — unlike `restart`, which cuts them off outright.

## Wrapping up

Putting Nginx in front of your applications as a reverse proxy isn't complicated, but it does require remembering three things: always pass the `Host`, `X-Real-IP`, and `X-Forwarded-Proto` headers, because the app behind it has no other way of knowing who's actually asking for what; handle WebSocket separately if you need it; and always test the configuration with `nginx -t` before reloading. With those three points covered, you can run as many apps as you like on a single server, with one place to manage domains, certificates, and security.
