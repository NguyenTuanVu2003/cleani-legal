# CleanAI — Public legal pages

These pages are published at **https://nguyentuanvu2003.github.io/cleani-legal/**.

- Privacy: https://nguyentuanvu2003.github.io/cleani-legal/privacy.html
- Terms: https://nguyentuanvu2003.github.io/cleani-legal/terms.html
- Support: https://nguyentuanvu2003.github.io/cleani-legal/support.html
- Data deletion: https://nguyentuanvu2003.github.io/cleani-legal/data-deletion.html
- Vietnamese privacy: https://nguyentuanvu2003.github.io/cleani-legal/vi/privacy.html

Source repository: https://github.com/NguyenTuanVu2003/cleani-legal

This folder contains the public Privacy Policy, Terms of Use, Support and Data Deletion pages for **CleanAI: Phone Storage Cleaner**.

## Pages

| Page | English | Vietnamese |
|---|---|---|
| Legal center | `index.html` | `vi/index.html` |
| Privacy Policy | `privacy.html` | `vi/privacy.html` |
| Terms of Use | `terms.html` | `vi/terms.html` |
| Support | `support.html` | `vi/support.html` |
| Data Deletion | `data-deletion.html` | `vi/data-deletion.html` |

The site is static: no cookies, no analytics, no external fonts, no JavaScript. The
Android app has optional Firebase diagnostics; the website itself does not.

## Before publishing

1. **Replace the support email** `nguyentuanvu260803@gmail.com` if you want to use a branded address such as `support@your-domain.com`. It appears in all English and Vietnamese pages.
2. **Replace `YOUR-DOMAIN`** in `sitemap.xml` and `robots.txt` with the final public domain.
3. Update the effective date only if you materially change the policies.
4. Confirm the legal entity/developer name used on Play Console matches “CleanAI”.
5. Re-read the policy if you enable Pro, ads, accounts, cloud features, or change what Diagnostics collects. The current policies describe an offline-first app with optional Firebase diagnostics (off by default) and no advertising SDK.

## Deploy to GitHub Pages

1. Create a public GitHub repository, for example `cleani-legal`.
2. Upload the contents of this `legal/` folder to the repository root (not the `legal/` folder itself as a subfolder).
3. Repository **Settings → Pages**:
   - Source: “Deploy from a branch”
   - Branch: `main` / root
4. GitHub will publish:
   - `https://<username>.github.io/cleani-legal/`
   - Privacy URL: `https://<username>.github.io/cleani-legal/privacy.html`
5. Optional: add a custom domain (`legal.your-domain.com`) in Pages settings and create the DNS record GitHub asks for.

`.nojekyll` is included so GitHub Pages serves all files directly.

## Deploy to Cloudflare Pages / Netlify

- **Cloudflare Pages**: create a project, connect the repository, build command empty, output directory `/` (or upload the folder via Direct Upload). Use the resulting `*.pages.dev` URL.
- **Netlify**: drag the `legal/` folder onto Netlify Drop, or connect the repository and leave build command empty with publish directory `/`.

## URLs to give Google Play

Use the final, stable HTTPS URL. Do not use localhost or a temporary tunnel.

- Privacy policy: `https://YOUR-DOMAIN/privacy.html`
- Terms: `https://YOUR-DOMAIN/terms.html`
- Support: `https://YOUR-DOMAIN/support.html`
- Data deletion: `https://YOUR-DOMAIN/data-deletion.html`

## Play Console Data safety mapping (current build)

The current app:

- has no account system;
- processes photos/videos on-device and never uploads media;
- has no advertising SDK;
- includes Firebase Analytics + Crashlytics, but **Diagnostics is off by default**; only after opt-in does it send anonymous usage events and crash logs (never photos, file names, or EXIF);
- requests media read permission, legacy write permission on Android 8–9 only, and INTERNET only for optional diagnostics;
- Pro/Billing is currently disabled; the manifest still includes the BILLING permission for a future release.

Suggested Data safety answers for the current free build:

- Data collected: **App activity → Other actions**, **App info & performance → Crash logs**, **App info & performance → Diagnostics**, **Device or other IDs**, **Approximate location** (country/region only). All are **optional** and apply only when the user enables Diagnostics.
- Data shared: **None** (Google Firebase processes data as a service provider under its data processing terms).
- Data encrypted in transit: **Yes**.
- Photos/videos/files, contacts, microphone, camera: **Not collected**.
- Data processed ephemerally: media is processed on-device (the App does not receive it on a server).
- Data deletion: users can clear app data/uninstall or request diagnostics deletion; see `data-deletion.html`.

If you enable Pro, ads, accounts, a backend, or change the diagnostics provider, update the Privacy Policy and the Data safety form before shipping.

## Preview locally

From the `legal/` directory:

```powershell
npx serve .
```

Then open `http://localhost:3000`. For a quick public preview, use a temporary tunnel, but replace it with permanent hosting before submitting to Google Play.

## Important

This is a practical policy draft for the app as implemented, not legal advice. For a commercial launch in multiple countries, have a lawyer review the privacy policy, terms, governing law and consumer-rights wording.
