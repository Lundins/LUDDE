MIN HÄLSOCOACH – INSTALLERBAR WEBBAPP (PWA)

Innehåll:
- index.html: appen
- manifest.webmanifest: installationsinformation
- sw.js: offline-cache
- icon-192.png och icon-512.png: appikoner

VIKTIGT:
En PWA kan inte installeras från en lokal file://- eller content://-adress.
Filerna måste publiceras på en HTTPS-adress (t.ex. GitHub Pages eller annan statisk webbhost).
När sidan öppnas via HTTPS i Chrome på Android: meny ⋮ > Installera appen
(eller Lägg till på startskärmen, beroende på Chrome-version).

Data i den nuvarande appen sparas lokalt i webbläsaren. Exportera säkerhetskopia innan du rensar webbläsardata eller byter enhet.
