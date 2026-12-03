# Author website

A plain static site: `index.html`, `favicon.svg`, and this README. No build step, no framework. Vercel serves it as-is.

## 1. Personalize (10 minutes)

The site lists **hello@kmmistrot-author.com** as your contact email. That address only works once you set it up: most registrars offer free email forwarding (point `hello@` at your personal inbox), or use Google Workspace / Zoho Mail for a full mailbox. To use a different address, Find & Replace `hello@kmmistrot-author.com` in `index.html`.

Then fix these links, which currently point to `#`:

- **Writing section**: "Read the series" and "See the spotlights" → your Guild editorial / spotlight URLs
- **Contact section**: Guild website, Instagram, Bluesky (delete any you don't use)

Also check:
- **About section**: the bio is a draft. Edit it, then delete the small "Draft bio" line under it.
- **Author photo**: replace the drawn figure in `<div class="portrait">` with
  `<img src="photo.jpg" alt="Kricket Marie Mistrot" style="width:100%;height:100%;object-fit:cover">`
  and put `photo.jpg` in the same folder.
- **"Coming soon" podcast card**: remove it if you're not ready to announce Never Write Alone.
- **"Seeking representation"** badge: change once you sign with an agent.

## 2. Newsletter signup

The form works with any provider that accepts a plain HTML form post (Buttondown, MailerLite, Kit/ConvertKit, Mailchimp). Copy the form "action" URL from your provider's embed code and paste it here:

```html
<form id="signup" method="post" target="_blank" data-action="PASTE-URL-HERE">
```

Make sure the email field name matches what your provider expects (`email` works for Buttondown; Mailchimp uses `EMAIL`, so change `name="email"` to `name="EMAIL"`).

Until you add a URL, the form tells visitors to email you instead.

## 3. Put it online (GitHub + Vercel)

1. On GitHub, create a new repository (e.g. `author-site`). Public or private both work.
2. Upload `index.html` and `favicon.svg` (and `photo.jpg` if you add one): **Add file → Upload files → Commit**.
3. In Vercel: **Add New → Project → Import** that repository. Framework preset: **Other**. No build command. Click **Deploy**.
4. In the Vercel project: **Settings → Domains → Add** `kmmistrot-author.com` (and `www.kmmistrot-author.com`; Vercel will offer to redirect one to the other). Vercel shows the DNS records to add at your domain registrar (usually an A record for the root domain and a CNAME for `www`). It can take a few minutes to a few hours to go live.

From then on, every change you commit to GitHub redeploys the site automatically.
