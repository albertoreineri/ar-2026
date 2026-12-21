---
title: ".htaccess: a practical guide to the rules you'll actually use"
date: 2026-12-21
description: "How to use the .htaccess file on Apache hosting to set up redirects, block access to sensitive files, customize error pages, and turn on caching and compression."
tags: ["Guides", "Web Dev"]
translationKey: "htaccess-practical-guide"
---

If your site runs on Apache hosting (which covers most shared hosting, including nearly every WordPress install out there), there's a file you've probably run into without quite knowing what it does: **.htaccess**. It lives in your site's root folder, starts with a dot so it's hidden by default, and can do genuinely useful things without touching the server's main configuration or asking your host for anything.

Here are the rules I reach for most often, explained so you can copy and adapt them without needing to decode every line — but still understanding what happens if something goes wrong.

## What .htaccess is and how it works

**.htaccess** (short for "hypertext access") is a configuration file that Apache reads on every request, folder by folder, starting from the site's root. There's nothing to restart: save the file and the change is live on the next request.

The key thing to understand is the order: Apache evaluates rules top to bottom, and in most cases **the first rule that matches wins** — the ones below it are simply never considered for that request.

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

The circle at the top is the incoming request, the three stacked boxes are the rules in the file read in order, the dark one with the yellow dot is the first one that actually matches, and the box on the right is what reaches the browser — the rules below the highlighted one are never even considered.

One more thing worth knowing: on a lot of shared hosting, .htaccess is the **only** way you get to change the server's behavior, since you don't have access to Apache's main config files. That's why it's so widely used — but on a server where you control Apache (or Nginx) yourself, it's better to put the same rules directly in the virtual host config, since those get read once at startup instead of on every single request.

## Redirect: from HTTP to HTTPS

The most common redirect, especially right after setting up an SSL certificate (see the guide on [Let's Encrypt and Certbot](/en/lets-encrypt-certbot-free-ssl-certificates/) if you haven't yet):

```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

`RewriteEngine On` turns on the URL-rewriting engine — without this line, no `RewriteRule` works at all. `RewriteCond` is the condition: here it means "if the request isn't already HTTPS." The `R=301` matters for SEO: it's a **permanent** redirect, which tells search engines to update their index to the new version instead of keeping both around.

## Redirect: www to non-www (or the other way around)

Having both `yoursite.com` and `www.yoursite.com` respond without a redirect is a classic SEO mistake: search engines treat them as two different sites with duplicate content. Force a single version like this:

```apache
RewriteEngine On
RewriteCond %{HTTP_HOST} ^www\.yoursite\.com$ [NC]
RewriteRule ^(.*)$ https://yoursite.com/$1 [L,R=301]
```

The `[NC]` flag makes the check case-insensitive, and `$1` in the rule reuses whatever the `RewriteRule` pattern captured in parentheses — in this case, the full path requested after the domain.

## Blocking access to sensitive files and folders

Some files should never be reachable from a browser: config files, backups left behind by accident, logs. A couple of rules I use almost everywhere:

```apache
<FilesMatch "\.(env|log|sql|bak|ini)$">
    Require all denied
</FilesMatch>

<Files "wp-config.php">
    Require all denied
</Files>
```

`<FilesMatch>` uses a regular expression to catch every file with those extensions, anywhere in the site. `Require all denied` is the modern Apache 2.4 syntax (if your host still runs Apache 2.2, the equivalent directive is `Deny from all`), and it blocks access with a 403 no matter who's asking. The second block specifically targets `wp-config.php`: it holds WordPress's database credentials, and even though it shouldn't normally be reachable from the outside, adding this rule costs two lines and removes one more thing to worry about.

Watch out for a common mistake: protecting `wp-config.php` with a rule placed inside the `wp-admin` folder does nothing, because the file lives in the root. Rules in `.htaccess` only apply to the folder the file sits in and its subfolders, not to the whole site if the file is somewhere else.

## Custom error pages

A default 404 is a poor experience for both visitors and SEO (a well-designed error page with a link back to the homepage or search noticeably cuts bounce rate):

```apache
ErrorDocument 404 /404.html
ErrorDocument 500 /500.html
```

The path is relative to the site root, and the file needs to actually exist: if `/404.html` isn't there, Apache just falls back to its own default error page, with an extra warning in the logs.

## Caching and compression to speed up your site

Two directives that often make more of a difference than hours spent optimizing images:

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

The `mod_deflate` block compresses the response before sending it to the browser: for text-based files like HTML, CSS and JS, the bandwidth savings are often 70-80%. The `mod_expires` block tells the browser how long it can keep a resource in its local cache before asking the server for it again — especially useful for images and static assets that rarely change. The `<IfModule>` wrapper around each block is a safety net: if the module isn't enabled on the server, Apache just skips those lines instead of throwing an error.

## How to avoid a 500 Internal Server Error

The most common .htaccess mistake isn't a rule that quietly fails to work as expected — it's a rule that takes down the entire site with a 500. It almost always comes down to one of two things:

- **A module that isn't available**: if you use `RewriteEngine` but `mod_rewrite` isn't enabled on the server (rare, but it happens on very cheap hosting), you get an immediate 500. Wrapping your rewrite rules in `<IfModule mod_rewrite.c>` sidesteps the problem.
- **Invalid syntax**: an unclosed parenthesis, a malformed regex, a misspelled flag. Apache doesn't "skip it and move on" — it blocks the entire site until you fix it.

Which is why the practical rule is: **never edit this file in production without a backup**. Before saving, copy the current contents somewhere safe (even just a text file next to it), make your change, then test. If something breaks and you lose access to the hosting panel because of the 500, the way out is always the same: connect via FTP or SSH and rename `.htaccess` to something like `.htaccess.bak`, which brings the site back online with the default rules while you figure out what went wrong.

## Wrapping up

.htaccess isn't a file to be afraid of, but it's not one to edit by blindly pasting rules you found online either. Four things worth actually remembering: rules are read top to bottom and the first match wins; redirecting to HTTPS and to a single version of your domain (www or non-www) is almost always worth having; blocking sensitive files like `.env` and `wp-config.php` costs almost nothing and prevents real problems; and before saving any change in production, always keep a backup copy of the file as it was.
