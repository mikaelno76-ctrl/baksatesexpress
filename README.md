# Relationspiloten – Baksätes-Express 🚕

En lekfull 3-minuters smakbit av [Relationspiloten](https://relationspiloten.pages.dev) för passagerare i baksätet. Nås via QR-kod i taxin.

**Spela:** https://mikaelno76-ctrl.github.io/baksatesexpress/

## Sidor

| Fil | Vad |
| --- | --- |
| `index.html` | Själva Baksätes-Express (allt i en fil) |
| `integritet.html` | Integritetstexten för passagerarna |
| `forare.html` | Förarpanelen: byt förarkod, se statistik, radera alla profiler (adminlösenord krävs) |

## Flödet

1. **Förarkod + 18+** – passageraren skriver in koden som föraren säger högt och kryssar i två rutor (18 år, samtycke till AI-delen). Koden kontrolleras på servern.
2. **Mini-rollspel** – tre snabba ronder på nattfärjan i skärgårdsstormen
3. **360° Ansiktskompass** – svep ansikten i valfri riktning efter första impulsen
4. **Känslo-Seismograf** – rita med tummen till musiken
5. **Somatisk projektion** – dra upp färg och form på fem konstverk
6. **Röst ➔ AI-målning** – berätta kort, AI:n målar och ger en snabbprofil
7. **Frivillig matchning** – bara med två aktiva kryss sparas en sammanfattning av svaren. Passageraren får en personlig nyckel för att se matchningar, se allt som är sparat och radera.

## Integritet i korthet

- Under turen sparas ingenting. Svaren skickas till Gemini via Cloudflare-workern för att skapa bild och profil.
- Matchningen sparar bara sammanfattade poäng, arketyp, slumpat alias och datum. Aldrig namn, röst, fritext, klockslag eller plats.
- Nyckeln lagras bara som sha256-hash. Förarkod och adminlösenord lagras bara som bcrypt-hash.
- Profiler raderas efter 30 dagar (pg_cron varje natt kl. 03.17 svensk tid) och kan raderas direkt med nyckeln.
- Nya profiler syns för andra först dagen efter, och matchningar visas först när poolen har minst 20 profiler.
- Felaktiga kod- och nyckelförsök begränsas.

## Databasen (Supabase, Frankfurt)

Allt ligger i schemat `bx_private`, som inte exponeras via API:t. Sidan anropar bara de här funktionerna:

| Funktion | Gör |
| --- | --- |
| `bx_check_code(p_code)` | Kontrollerar förarkoden |
| `bx_save_profile(p_code, p_key, p_archetype, p_features)` | Sparar en profil (kräver förarkoden igen) |
| `bx_my_profile(p_key)` | Visar exakt vad som är sparat |
| `bx_my_matches(p_key)` | Topp tre matchningar med poäng |
| `bx_delete_profile(p_key)` | Raderar profilen direkt |
| `bx_admin(p_pass, p_action, p_value)` | Förarpanelens funktioner |

Migrationerna `baksatesexpress_matchning` och `baksatesexpress_daglig_stadning` finns under Database → Migrations i Supabase.

## GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → Branch `main` / `/ (root)` → Save.
