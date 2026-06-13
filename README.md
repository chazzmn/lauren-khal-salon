# Lauren Khal Salon — site notes

Static multi-page site (Home / Services / Gallery / About / New Clients / Book). Vercel-ready.

## Strategy baked in
Fresha keeps doing the instant bookings (`book.html` links out — swap in the real Fresha URL), while the consultation + enquiry forms build a direct client list Lauren owns. Over time the "new client" funnel reduces platform dependence.

## Setup
1. **Forms**: Formspree IDs in `new-clients.html` and `book.html` (`YOUR_FORM_ID`).
2. **Fresha**: replace `https://www.fresha.com/` placeholder with her real booking link.
3. **Details**: search-replace phone `01392 000 000` / `+441392000000`, real address/postcode (placeholder `EX4 1AA`), hours, prices. Rewrite the About page in Lauren's own voice — it's marked.
4. **Photos**: gallery + portrait placeholders → real work photos.

## SEO
HairSalon JSON-LD incl. aggregateRating (5.0 / 92 — update as reviews grow); targets "hairdresser St Thomas Exeter", "hair salon Cowick Street", "balayage Exeter".
