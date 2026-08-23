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

`.github/workflows/deploy.yml` builds the site with Hugo extended on a GitHub
runner and publishes the result to **Cloudflare Pages** (project `judo-ws`),
which serves <https://auburnjudo.club>.

Watch runs under the repository's **Actions** tab; you can also re-run one from
there ("Run workflow") without pushing.

### Why GitHub Actions builds it, and not Cloudflare

Cloudflare Pages can build straight from the repo, and used to. Its build image
was pinned to **Hugo 0.111.3**, which predates the template system these layouts
use, so a Cloudflare-side build now fails outright. Building on a runner where
the Hugo version is pinned in the workflow removes that whole class of problem —
and it fixed a second bug: the old Cloudflare build injected a preview
deployment hostname as the baseURL, which is why the live site's logo linked to
`471660d2.judo-ws.pages.dev`. The workflow passes no `--baseURL`, so `hugo.toml`
is the single source of truth.

### Setup status

Both repository secrets are already configured:

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_API_TOKEN` — needs the **Cloudflare Pages → Edit** permission. A
  DNS-scoped token will not work; the publish step fails with an authentication
  error if the permission is missing or the token expires.

**One manual step remains.** Cloudflare's own git integration for the `judo-ws`
project is still connected, so every push triggers two builds: this workflow,
and Cloudflare's own build. Cloudflare's fails — its image is pinned to Hugo
0.111.3, which predates the template system these layouts use.

That is noisy but not dangerous: a build that fails never publishes, so it
cannot overwrite a good deployment. To silence it:

> Cloudflare → Workers & Pages → **judo-ws** → Settings → Builds & deployments →
> disconnect the GitHub repository.

This cannot be done through the API — the endpoint accepts the change and
silently ignores it — so it has to be the dashboard.

While it stays connected, ignore the failing Cloudflare deployments in the
project's Deployments list; the one that matters is whichever this workflow
published.

## Custom domain: auburnjudo.club

**Already configured — no DNS changes are needed.** The domain is registered in
Cloudflare and points at the Pages project:

| Type | Name | Content | Proxy |
|---|---|---|---|
| CNAME | `@` | `judo-ws.pages.dev` | Proxied (orange) |
| CNAME | `www` | `judo-ws.pages.dev` | Proxied (orange) |

Proxied is correct here. Cloudflare Pages is served through Cloudflare's own
edge, so the orange cloud is required, and TLS is issued and renewed
automatically. (If you ever move this site to GitHub Pages, that advice inverts
completely — GitHub's certificate is issued by an HTTP challenge that a proxied
record intercepts, so records would have to be grey-cloud until the certificate
is issued.)

`baseURL` in `hugo.toml` must match the domain. It is the only place the
production URL is written.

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
Check the Actions tab for a failed run, and confirm you pushed to `main`. If the
run is green but the site is stale, check Cloudflare → Workers & Pages → judo-ws
→ Deployments to see which deployment is serving production.

**The publish step fails with an authentication error**
`CLOUDFLARE_API_TOKEN` is missing, expired, or lacks the Cloudflare Pages → Edit
permission. A DNS-scoped token will not work.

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
- **The build happens in CI, not in Cloudflare.** See "Why GitHub Actions builds
  it" above — Cloudflare's build image is too old for these templates.
- **`resources/` is never committed.** `[caches.images]` in `hugo.toml` points
  Hugo's image cache at the build cache directory, which is what lets CI cache it
  properly. Committing generated output was a workaround for this and is no
  longer needed.
- **Colours are defined once**, as custom properties at the top of
  `assets/css/main.css`, and all pairings meet WCAG AA contrast in both light and
  dark mode. If you change them, re-check the contrast.
