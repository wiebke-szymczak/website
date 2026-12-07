# wiebke-szymczak.com

Quarto-Website, veröffentlicht über GitHub Pages.

## Lokal ansehen

1. Quarto installieren: https://quarto.org/docs/get-started/
2. Im Ordner: `quarto preview` – öffnet die Seite im Browser und aktualisiert bei jeder Änderung.

## Veröffentlichen

1. Auf GitHub ein Repository anlegen (z. B. `website`) und diesen Ordner hochladen.
2. Repository → Settings → Pages → Source: **GitHub Actions**.
3. Jeder Push auf `main` baut und veröffentlicht die Seite (`.github/workflows/publish.yml`).

## Eigene Domain

1. Settings → Pages → Custom domain: `wiebke-szymczak.com` (die Datei `CNAME` ist bereits angelegt).
2. Beim Domain-Anbieter DNS setzen:
   - A-Records für `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME für `www`: `wiebke-szymczak.github.io`
3. Nach der DNS-Umstellung „Enforce HTTPS“ aktivieren.
4. Erst danach die Domain bei Weebly lösen.

## Offene Punkte

Alle Stellen mit `TODO` suchen und ersetzen (GitHub-Name, ORCID, Publikationen, CV-Daten, Impressum). Porträt unter `images/portrait.jpg`, CV unter `files/cv.pdf` ablegen.
