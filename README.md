# BrightSpark Apps – website

Plain HTML + CSS static site. No frameworks, no build step.
Everything that gets published lives in the **`public/`** folder (this README stays private).

Live URL (after deploy): https://brightsparkapps.pages.dev

---

## Folder structure

```
BrightSparksApps/
├── README.md                  ← this file (NOT published)
├── .gitignore
└── public/                    ← upload THIS folder to Cloudflare Pages
    ├── index.html             ← Home: tagline, about, apps, contact
    ├── privacy-policy.html    ← General privacy policy (Google Play)
    ├── account-deletion.html  ← Account & data deletion instructions (Google Play)
    ├── 404.html               ← Not-found page (Cloudflare uses it automatically)
    ├── _headers               ← Security/cache headers for Cloudflare Pages
    ├── robots.txt
    ├── sitemap.xml
    ├── google-xxxxxxxxxxxx.html   ← ADD the Google Search Console file here (see below)
    └── assets/
        ├── css/style.css      ← all styling (accent colour etc. at the top)
        └── img/
            ├── favicon.svg    ← browser tab icon
            └── logo.svg       ← full logo (icon + "BrightSpark Apps")
```

---

## 1. Fill in your details (do this before deploying)

These placeholders appear in several files. Use your editor's **Find in Files / Replace All**
(VS Code: `Cmd+Shift+H`) on the `public` folder and replace each one everywhere:

| Find this               | Replace with                                   |
|-------------------------|------------------------------------------------|
| `[Your Full Name]`      | Your full name (as on the Udyam certificate)   |
| `[Door No.]`            | Door / house number                            |
| `[Road/Locality]`       | Road or locality                               |
| `[Village/Town]`        | Village or town                                |
| `[PIN]`                 | 6-digit PIN code                               |
| `+91 XXXXX XXXXX`       | Your phone, e.g. `+91 98765 43210`             |
| `+91XXXXXXXXXX`         | Same phone with no spaces (used in `tel:` links) |

The full address is written in this format everywhere – make it match your Udyam certificate
**character for character** (same spelling, commas and order):

```
[Door No.], Battipadavu House, [Road/Locality], [Village/Town], Kasaragod, Kerala – [PIN], India
```

If your certificate has no road/locality, delete `[Road/Locality], ` (including the comma) everywhere.

Check nothing was missed – this should print nothing:

```bash
grep -rn -e "\[Your Full Name\]" -e "\[Door No\.\]" -e "\[Road/Locality\]" -e "\[Village/Town\]" -e "\[PIN\]" -e "XXXXX" public
```

Optional edits (search for `CUSTOMIZE` in the HTML files):
- **index.html** – the 1–2 lines about the kind of apps you make, and the three app cards
  (when an app is live, replace its "Coming soon" badge with a link to its Play Store page).
- **privacy-policy.html** – remove third-party services you don't use (Firebase / AdMob),
  list your apps, and update the "Effective date".
- **account-deletion.html** – adjust the in-app menu path (Settings › Account › Delete account)
  or remove Option 1 if your app has no in-app deletion.

> The privacy policy is a solid general template, not legal advice. Re-read it against what
> each app actually does before you submit it to Google Play.

---

## 2. Google Search Console verification

**Option A – HTML file (what you asked for)**
1. In Search Console, add a **URL prefix** property: `https://brightsparkapps.pages.dev/`
2. Choose **HTML file**, download the file (named like `google1a2b3c4d5e6f.html`).
3. Put it, unchanged, directly inside **`public/`** (next to `index.html`). Don't rename or edit it.
4. Re-deploy (see below), then open `https://brightsparkapps.pages.dev/google1a2b3c4d5e6f.html`
   in a browser to confirm it loads, and click **Verify** in Search Console.

Note: Cloudflare Pages removes `.html` from URLs (it redirects `/google…html` → `/google…`).
Google normally still accepts this. If verification fails, use Option B.

**Option B – HTML meta tag (most reliable on Cloudflare Pages)**
1. Choose **HTML tag** in Search Console and copy the `<meta name="google-site-verification" …>` tag.
2. In `public/index.html`, find the comment `GOOGLE SEARCH CONSOLE – OPTION B` in the `<head>`
   and paste the tag just below that comment block.
3. Re-deploy, then click **Verify**.

Keep the file / tag in place permanently – removing it un-verifies the site.

---

## 3. Deploy to Cloudflare Pages (direct upload)

1. Log in at https://dash.cloudflare.com
2. Left menu: **Workers & Pages** → **Create** (button, top right).
3. Choose the **Pages** tab → **Upload assets** (“Use direct upload”).
4. **Project name:** `brightsparkapps` → **Create project**.
   (The name decides the URL: `https://brightsparkapps.pages.dev`. If it says the name is
   taken, you'll get a different URL – then update the URLs in `index.html`, `privacy-policy.html`,
   `account-deletion.html`, `robots.txt` and `sitemap.xml`.)
5. Drag the **`public`** folder (or its contents) into the upload box – or click *select from computer*
   → *Select folder* and pick `public`.
6. Click **Deploy site**. Wait for “Success”, then open `https://brightsparkapps.pages.dev`.

**Updating later:** Workers & Pages → `brightsparkapps` → **Create deployment** (top right) →
upload the `public` folder again → **Save and deploy**.

### Later: connecting Git instead

A project created with direct upload can't be switched to Git later. When you're ready for Git:
1. Push this folder to a GitHub repo.
2. Either delete the direct-upload project first (to keep the `brightsparkapps` name), or create the
   Git project with the same name if available.
3. Workers & Pages → Create → Pages → **Connect to Git** → pick the repo.
4. Build settings: Framework preset **None**, Build command **(leave empty)**,
   Build output directory **`public`**.

---

## 4. URLs to use

| Where                                         | URL                                                   |
|-----------------------------------------------|-------------------------------------------------------|
| D-U-N-S / Play Console organisation website   | `https://brightsparkapps.pages.dev`                   |
| Play Console → App content → Privacy policy   | `https://brightsparkapps.pages.dev/privacy-policy`    |
| Play Console → Data safety → Delete account URL | `https://brightsparkapps.pages.dev/account-deletion` |

Tip for verification: use the **same** business name, address, email and phone on the website,
your Udyam certificate, your D-U-N-S profile and your Play Console account.
