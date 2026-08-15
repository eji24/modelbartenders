# Model Bartenders — Website Rebuild

Single-page site. No build step, no dependencies, no framework.
Open `index.html` in a browser and it works.

Built by IKHIFA WORKS.

---

## Before launch — three things

Open `index.html` and find the **SITE CONFIG** block at the very top.
It is the first thing in the file. Edit these three lines and nothing else.

```js
window.MB_CONFIG = {
  email: "info@modelbartenders.com",   // 1. Michael's real booking inbox
  phone: "",                            // 2. Direct line, e.g. "(212) 555-0100"
  formEndpoint: ""                      // 3. Formspree URL (see below)
};
```

**1. Email** — the address enquiries go to. Appears in the contact block and is
used as the fallback if the form endpoint is not set.

**2. Phone** — leave as `""` and the phone row is hidden completely.
Add a number and the row appears with a tappable `tel:` link.

**3. Form endpoint** — the booking form works either way:

| `formEndpoint` | Behaviour |
|---|---|
| Empty `""` | Form opens the visitor's email app with everything pre-filled |
| Formspree URL | Form submits silently in the background, shows a thank-you message |

Formspree is the better experience. Free tier covers 50 submissions/month:

1. Go to formspree.io and sign up
2. Create a new form, point it at Michael's inbox
3. Copy the endpoint URL (looks like `https://formspree.io/f/abcdwxyz`)
4. Paste it into `formEndpoint`

---

## Photos

All images live in `/images/`. To swap one, drop a new file in with the same
filename. No code changes needed.

To change which photo appears where, edit the `MB_PHOTOS` block below the
config block — it maps names to file paths.

Current roster photos are archival. When Michael supplies current talent
photos, replace `plate1.jpg` through `plate4.jpg` and `extra1-3.jpg`.

---

## Deploying to GitHub Pages

```bash
git init
git add .
git commit -m "Model Bartenders site"
git branch -M main
git remote add origin https://github.com/USERNAME/modelbartenders.git
git push -u origin main
```

Then: repo → Settings → Pages → Source: `main` branch, `/ (root)` → Save.

Site goes live at `https://USERNAME.github.io/modelbartenders/`

### Pointing modelbartenders.com at it

At the domain registrar, set:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | USERNAME.github.io |

Then in the repo: Settings → Pages → Custom domain → `modelbartenders.com`
→ tick **Enforce HTTPS**.

---

## Important: the current site is compromised

modelbartenders.com is running a hacked WordPress install. The `/models/` page
body has been fully replaced with counterfeit-goods spam, and casino links are
injected into the footer sitewide. This is live right now and visible to Google.

Do not migrate the old WordPress install. Deploy this as a clean replacement and
take the old install offline. Any content still needed should be copied by hand,
not imported.

---

## Content still to replace

- **Testimonials** — currently illustrative. Swap in real client quotes.
- **Roster photos** — archival. Michael confirmed none of these people are
  currently on the roster; photos are cleared for use but carry no names.
- **Press** — all five entries are real, with live links verified.
