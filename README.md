# Sito TwoYou Agency — twoyouagency.it

Sito statico di una pagina. Nessun database, nessun login, nessun CMS.

## Come va online
Ogni **Push** su `main` da GitHub Desktop fa ripartire la pubblicazione su Cloudflare.
In un minuto circa il sito online è aggiornato.

## Cosa c'è dentro
- `index.html` — tutto il sito (testi, grafica, animazioni) in un unico file
- `privacy.html` — informativa privacy
- `assets/` — loghi dei clienti, copertine dei video, foto del team
- `fonts/` — i caratteri, ospitati qui e non su server esterni
- `wrangler.jsonc` — dice a Cloudflare cosa pubblicare
- `_headers` — intestazioni di sicurezza
- `robots.txt`, `sitemap.xml` — per i motori di ricerca

## Dove arrivano i contatti
Il modulo scrive su Google Form/Sheet e apre WhatsApp al numero dell'agenzia.
Le impostazioni stanno in fondo a `index.html`, nella riga `const CONFIG`.

## Da completare
- Partita IVA, sede legale e dati identificativi nel footer e nella privacy policy
