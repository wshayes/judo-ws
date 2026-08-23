# Auburn Judo Club — website

The site for the [Auburn Judo Club](https://auburnjudo.club), an adults-only,
non-competitive judo club that practises at the Auburn Sportsman's Club in
Auburn, Massachusetts.

Built with [Hugo](https://gohugo.io). No theme, no JavaScript, no build tooling
beyond Hugo itself. Pushing to `main` publishes the site.

---

## Editing the site

Most changes are edits to a Markdown file in `content/`. You do not need to
understand Hugo to make them.

| I want to change… | Edit this |
|---|---|
| Class times, cost, address (everywhere at once) | `hugo.toml`, the `[params]` block |
| The headline and the three "Why people stay" blocks | `content/_index.md` |
| The Classes page | `content/classes.md` |
| The joining steps | `content/get-started.md` |
| Instructor bio, club description | `content/about.md` |
| Questions and answers | `content/faq.md` |
| Gallery captions | `content/gallery/index.md` |
| Colours, fonts, spacing | `assets/css/main.css` (the `:root` block at the top) |

### Adding gallery photos

1. Save the photo as a **JPEG** into `content/gallery/images/`.
   Please don't add PNGs — photographs as PNG are roughly 4× larger for no
   visible gain, and that is what made the old site slow.
2. If you want a caption, add a line to the `resources:` list in
   `content/gallery/index.md`. The `src` accepts wildcards, so one line can
   caption a whole set:

   ```yaml
   resources:
     - src: 'images/kimm_tomoe_nage_*'
       title: 'Tomoe nage — Kimm'
   ```

   The caption is also the image's alt text, which is what screen readers and
   search engines read. A photo with no matching line still works — it falls
   back to a generic description.

Hugo resizes and converts everything to WebP automatically. Never commit
pre-resized copies.

### Changing the schedule

Class times appear on the home page, the Classes page and in the footer. The
footer and home page read from `hugo.toml`, so update `[params]` there — and
`content/classes.md`, which spells them out in prose.

---

## Running it locally

You need **Hugo extended** — the standard edition will not build this site,
because the gallery relies on WebP encoding that only the extended edition has.

```bash
brew install hugo          # macOS
hugo version               # must say "+extended"
```

Then:

```bash
hugo server
```

Open <http://localhost:1313>. Edits appear as you save.

To reproduce exactly what CI publishes:

```bash
hugo --gc --minify
```

Output goes to `public/`, which is deliberately not committed.

---

## How deploying works

Push to `main`. That's the whole process.

`.github/workflows/deploy.yml` builds the site with Hugo extended and publishes
it to GitHub Pages. You can watch a run under the repository's **Actions** tab,
and re-run it manually from there ("Run workflow") without pushing anything.

There is no build step to run by hand, and `public/` is never committed — the
old habit of committing built output is what broke deploys in 2023.

### First-time setup (once)

1. **Repository → Settings → Pages → Source: `GitHub Actions`.**
2. Push to `main` and confirm the workflow goes green.
3. Set up the custom domain (below).

---

## Custom domain: auburnjudo.club

DNS is managed in **Cloudflare**. Read the warning before you start — it is the
single most common way this goes wrong.

> [!WARNING]
> **Every GitHub-pointing record must be "DNS only" (grey cloud), not proxied
> (orange cloud).**
>
> GitHub gets its HTTPS certificate through an HTTP challenge: Let's Encrypt
> requests `http://auburnjudo.club/.well-known/acme-challenge/…` and expects
> GitHub's servers to answer. With Cloudflare's proxy on, Cloudflare answers
> instead, the challenge never reaches GitHub, and the certificate is never
> issued. GitHub shows *"Certificate not yet created"* and **Enforce HTTPS stays
> greyed out**.
>
> The nasty part: Cloudflare serves its own certificate, so the site looks
> perfectly fine in a browser with a padlock. You don't find out until the
> renewal fails months later.

### DNS records

In **Cloudflare → DNS → Records**, all with proxy status **DNS only**:

| Type | Name | Content |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `wshayes.github.io` |

Also set **Cloudflare → SSL/TLS → Edge Certificates → Always Use HTTPS = OFF**
while the certificate is being issued. It redirects the plaintext challenge and
breaks issuance just as effectively as the proxy does.

### Order of operations

1. Confirm the Actions deploy works first.
2. Add the DNS records above, all grey-cloud.
3. **Settings → Pages → Custom domain** → `auburnjudo.club` → Save.
   Wait for *"DNS check successful"*.
4. Wait for **"Certificate created"** — minutes to about an hour. Then tick
   **Enforce HTTPS**. Do not go further until this is ticked.
5. Optional: only now may you turn the A/AAAA records orange, and if you do, set
   **SSL/TLS encryption mode = Full (strict)** — anything less causes a redirect
   loop. **Leave the `www` CNAME grey**: GitHub's redirect and its ~90-day
   automatic certificate renewal both need unproxied reachability.

   Honestly, GitHub Pages is already on a CDN with free TLS. Unless you
   specifically want Cloudflare's analytics or WAF, skip step 5 entirely.

`static/CNAME` holds the domain so the setting survives redeploys, and
`baseURL` in `hugo.toml` must match it.

### If it gets stuck

*"Enforce HTTPS unavailable"* / *"Certificate not yet created"*: set every
GitHub-pointing record to grey cloud, then **remove and re-add** the custom
domain in Pages settings. Removing and re-adding is what re-triggers issuance —
DNS changes alone will not.

---

## Troubleshooting

**`hugo server` errors about WebP or image processing**
You're on the standard edition. `hugo version` must include `+extended`.

**A gallery photo doesn't appear**
It must be inside `content/gallery/images/` and be a real image file. Check the
extension matches the actual format — a PNG renamed to `.jpg` will fail, which
is a mistake this repo has made before.

**The build is slow the first time**
Hugo processes every photo into several WebP sizes on a cold cache, which takes
a few seconds. Afterwards it's near-instant locally, and CI caches the results
between runs.

**Local changes look right but the live site doesn't update**
Check the Actions tab for a failed run. Also confirm you pushed to `main`.

---

## Layout of the repository

```
content/           the pages, as Markdown
  gallery/images/  gallery photos (JPEG)
layouts/           HTML templates
  baseof.html      page shell: head, header, footer
  home.html        the home page
  page.html        ordinary pages
  gallery.html     the gallery grid and lightbox
  _partials/       the three inline SVG icons
assets/
  css/main.css     the entire stylesheet
  fonts/           self-hosted display font
  images/          logo, banner illustration, instructor portrait
static/            files copied verbatim (CNAME, apple-touch-icon)
hugo.toml          site configuration and club details
```

## Notes on how it's built

A few decisions worth knowing before changing things:

- **No JavaScript at all.** The lightbox uses the CSS `:target` selector, the FAQ
  uses native `<details>`, and the navigation simply wraps on small screens
  instead of hiding behind a menu button. Nothing to break, and everything works
  with the keyboard.
- **No theme.** The site previously used a theme as a git submodule, which had
  local edits that existed on one laptop and nowhere else, so a fresh clone built
  a different-looking site. Templates now live in this repository.
- **`resources/` is never committed.** `[caches.images]` in `hugo.toml` points
  Hugo's image cache at the build cache directory, which is what lets CI cache it
  properly. Committing generated output was a workaround for this and is no
  longer needed.
- **Colours are defined once**, as custom properties at the top of
  `assets/css/main.css`, and all pairings meet WCAG AA contrast in both light and
  dark mode. If you change them, re-check the contrast.
