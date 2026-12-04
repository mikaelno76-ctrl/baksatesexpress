# Relationspiloten – Baksätes-Express 🚕

En lekfull 3-minuters smakbit av [Relationspiloten](https://relationspiloten.pages.dev) för passagerare i baksätet. Nås via QR-kod i taxin.

**Spela:** https://mikaelno76-ctrl.github.io/baksatesexpress/

## De fem stegen

1. **Mini-rollspel** – tre snabba ronder på nattfärjan i skärgårdsstormen
2. **360° Ansiktskompass** – svep ansikten i valfri riktning efter första impulsen
3. **Känslo-Seismograf** – rita med tummen till musiken
4. **Somatisk projektion** – dra upp färg och form på fem konstverk
5. **Röst ➔ AI-målning** – berätta kort, AI:n målar och ger en snabbprofil

## Filer

- `index.html` – hela appen i en fil
- Bilder och musik hämtas från Supabase-bucketarna `arketyper` och `stimuli`
- AI-anropen går via Cloudflare-workern `relationspiloten.mikaelno76.workers.dev`

## GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → Branch `main` / `/ (root)` → Save.
