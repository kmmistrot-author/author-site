# Author website

A plain static site: `index.html`, `favicon.svg`, and this README. No build step, no framework. Vercel serves it as-is.

## 1. Personalize (10 minutes)

The site lists **hello@kmmistrot-author.com** as your contact email. That address only works once you set it up: most registrars offer free email forwarding (point `hello@` at your personal inbox), or use Google Workspace / Zoho Mail for a full mailbox. To use a different address, Find & Replace `hello@kmmistrot-author.com` in `index.html`.

Then fix these links, which currently point to `#`:

- **Writing section**: "Read the series" and "See the spotlights" → your Guild editorial / spotlight URLs
- **Contact section**: Guild website, Instagram, Bluesky (delete any you don't use)

Also check:
- **About section**: the bio is a draft. Edit it, then delete the small "Draft bio" line under it.
- **Author photo**: `author-photo.jpg` (800×1000). To change it, replace that file with a new one of the same name.
- **"Coming soon" podcast card**: remove it if you're not ready to announce Never Write Alone.
- **"Seeking representation"** badge: change once you sign with an agent.

## 2. Newsletter signup

The Newsletter section uses your EmailOctopus inline form (the `<script ... eomail5.com ...>` line inside `<div class="eo">`). Change the form's fields, colours and messages in EmailOctopus's form builder; the site picks up those changes automatically. Don't paste the same form code anywhere else on the page, or it stops working.

## 3. Put it online (GitHub + Vercel)

1. On GitHub, create a new repository (e.g. `author-site`). Public or private both work.
2. Upload `index.html` and `favicon.svg` (and `photo.jpg` if you add one): **Add file → Upload files → Commit**.
3. In Vercel: **Add New → Project → Import** that repository. Framework preset: **Other**. No build command. Click **Deploy**.
4. In the Vercel project: **Settings → Domains → Add** `kmmistrot-author.com` (and `www.kmmistrot-author.com`; Vercel will offer to redirect one to the other). Vercel shows the DNS records to add at your domain registrar (usually an A record for the root domain and a CNAME for `www`). It can take a few minutes to a few hours to go live.

From then on, every change you commit to GitHub redeploys the site automatically.

## 4. The blog

- `blog.html` is the list of posts. Instructions are written inside the file, just above the posts.
- `posts/post-template.html` is the starting point for a post written on this site. Instructions are inside it.
- `site.css` holds the look of every page (colours, fonts, spacing). Change it once and every page updates.

**Add a link to an article published elsewhere:** open `blog.html` → pencil icon → copy one block from `<!-- POST START -->` to `<!-- POST END -->` → paste it above the first post → change the date line, title, summary and link → Commit changes.

**Write a post on this site:** copy everything in `posts/post-template.html` → in the `posts` folder click **Add file → Create new file** → name it like `my-post-title.html` → paste, fill in the CAPITALS, write your paragraphs → Commit. Then add an entry for it on `blog.html` with the link `/posts/my-post-title.html`.

