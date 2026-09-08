# Repository images — social preview, README banner, og:image

Three surfaces show artwork for this project. Two are committed files that ship with the repo; **one is a manual upload only the repository owner can do**. This page covers all three, plus how to regenerate the artwork for a fork.

---

## 1. The GitHub social preview (manual, ~30 seconds)

This is the card GitHub renders whenever the **repository link** is shared — Slack, X, LinkedIn, iMessage, or GitHub's own link previews. There is **no API for it**: it must be uploaded in the web UI.

1. Open **`https://github.com/<owner>/<repo>/settings`** (repository → *Settings* → *General*).
2. Scroll to **Social preview**.
3. Click **Edit → Upload an image…**
4. Choose **`docs/assets/social-preview.png`** from your clone (1280×640, ~285 KB — GitHub's limit is 1 MB).
5. The preview updates immediately; no save button.

**Verify it took**: paste the repository URL into any chat app, or run

```bash
curl -s https://github.com/<owner>/<repo> | grep -o '<meta property="og:image"[^>]*>'
```

The value should point at `repository-images.githubusercontent.com`, **not** at an avatar URL. Caches on third-party sites can take minutes to refresh; GitHub's own preview is instant.

> Why manual: GitHub exposes no REST or GraphQL mutation for the social preview. Anyone automating repo setup has to leave this one step to a human.

---

## 2. The README banner (already committed)

`README.md` opens with the same artwork, linking to the repository:

```markdown
[![<alt text describing the product>](docs/assets/social-preview.png)](https://github.com/<owner>/<repo>)
```

Two constraints worth knowing before you change it:

- **Relative image path, absolute link.** The image `src` is relative so it renders on GitHub, in forks, and in the packaged docs. The link target is absolute.
- **The de-branding guard applies.** `scripts/check_no_pii.sh` runs in the pre-push gate and in CI, and it rejects the maintainer's domain on any current-guidance surface — including this line. If you point the banner at a live deployment, the guard will block the push. Point it at the repository, or (if you are the owner and it is genuinely an aside about the canonical instance) annotate the line with a `de-brand:canonical` marker — the README's contract allows exactly one such aside, and it is already used further down.

---

## 3. The site's `og:image` (served by the app)

The public site advertises `frontend/projects/public/src/assets/og-image.png` (1200×630) through `SeoService` as `og:image` and `twitter:image`, with `twitter:card: summary_large_image`. This is what appears when the **deployed site** is shared, and it is a different audience from the repository card.

A product decision lives here: shipping the product cover means sharing your portfolio shows the *template's* branding. If you want the deployed site to present **you** instead, replace that one file (or make it config-driven) and leave the repo artwork alone — nothing else in the SEO layer needs to change.

Verify what is actually served:

```bash
curl -sI https://<your-domain>/assets/og-image.png | head -3      # expect 200, image/png
curl -s  https://<your-domain>/ | grep -o 'og:image[^>]*'
```

---

## Regenerating the artwork (forks: do this first)

One script renders all three files deterministically — same input, byte-identical output, so a regeneration produces no spurious diff:

```bash
bash scripts/make-social-image.sh
```

Writes `docs/assets/social-preview.png` (1280×640), `frontend/projects/public/src/assets/og-image.png` (1200×630) and `docs/assets/social-preview-thumbnail.png` (320×160, used to prove legibility at small sizes).

**Rebrand it with environment variables** — no code edit:

```bash
BRAND_NAME="Your Product" \
BRAND_TAGLINE="what it does, in one line" \
BRAND_FEATURES="thing one · thing two · thing three" \
BRAND_URL="github.com/you/your-repo" \
bash scripts/make-social-image.sh
```

The renderer refuses rather than producing something broken:

- text that cannot fit the terminal frame at 60 % of the design size **throws**, naming the offending field, instead of shrinking forever;
- the embedded font is fetched over HTTPS, checked for a `wOF2` signature, and **SHA-256 pinned** — a bad response cannot poison the cache and silently render a fallback face;
- every output is asserted for exact dimensions, a 1 MB ceiling, and an **allowlist** of PNG chunks (`IHDR/PLTE/IDAT/IEND`) so no `tEXt`/`eXIf` metadata can smuggle a name, path or camera field into a public image.

Run `npm run lint` in `frontend/` to execute the renderer's own 16-case self-test (it runs browserless, so it works in CI).

---

## Checklist for a fresh fork

- [ ] `bash scripts/make-social-image.sh` with your `BRAND_*` values
- [ ] Update the README banner's alt text and link target
- [ ] Upload `docs/assets/social-preview.png` in *Settings → General → Social preview*
- [ ] Decide what the deployed site should advertise (product cover vs. your own card) and replace `og-image.png` if needed
- [ ] `bash scripts/check_no_pii.sh` — catches a maintainer domain left in the banner or docs
- [ ] Share the repo link somewhere and look at the card
