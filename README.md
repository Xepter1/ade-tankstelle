# Tankstelle Stettner – Website

Website für die **Tankstelle Stettner**, Sterneck 4, 84428 Buchbach.
Aufgebaut als schlanke statische Seite (nginx), paketiert in Docker – ideal für den Betrieb auf einem Raspberry Pi 5.

## Aufbau

```
.
├── docker-compose.yml      # ein Container: tankstelle-web
└── web/                    # statische Website (nginx)
    ├── Dockerfile
    ├── nginx.conf          # serviert die Seite, Weiterleitungen, Sicherheits-Header
    └── public/             # alle Inhalte: HTML, CSS, JS, Assets
        ├── index.html              # Onepager: alle Sektionen inkl. Über uns, Dokumente, Kontakt
        ├── impressum.html
        ├── datenschutz.html
        ├── css/ js/ assets/ downloads/
```

## Inhalte der Seite

Eine durchgehende Startseite (Onepager) mit: Hero · Kraftstoffe · Preis-Link zu clever-tanken · Zahlungsmethoden · Serviceleistungen · Über uns (Geschichte + Bildergalerie) · Dokumente/Transponder (Downloads) · Kontakt (E-Mail, Telefon, Google-Maps-Einbindung). Dazu **Impressum** und **Datenschutzerklärung** als eigene Seiten, plus Cookie-Hinweis. Die früheren Unterseiten `/ueber-uns`, `/dokumente`, `/kontakt` leiten per 301 auf die Abschnitte um.

Kontakt läuft ohne Formular: Der Knopf „E-Mail schreiben“ öffnet das E-Mail-Programm des Besuchers mit info@tankstelle-stettner.de als Empfänger, daneben stehen Telefonnummer und Adresse. Die Seite braucht deshalb keine Zugangsdaten und keine Umgebungsvariablen.

## Schnellstart (auf dem Raspberry Pi 5)

```bash
docker compose up -d --build

# Seite läuft danach auf:  http://<pi-ip>:8080
```

Stoppen: `docker compose down` · Logs: `docker compose logs -f`

> Das Image basiert auf `nginx:stable-alpine` und baut direkt für arm64 auf dem Pi.

## Deployment über Portainer (Git-Stack)

1. **Portainer → Stacks → Add stack**, Name z. B. `tankstelle`, Build method **Repository**.
2. Repository-URL `https://github.com/Xepter1/ade-tankstelle`, Reference `refs/heads/main`,
   Compose path `docker-compose.yml`. Authentication bleibt aus, solange das Repo öffentlich ist
   (bei einem privaten Repo: GitHub-Token mit „Contents: Read-only“).
3. Environment variables: keine nötig (optional `WEB_PORT`, Standard 8080).
4. **Deploy the stack** – Portainer klont das Repo und baut das Image auf dem Pi (Container `tankstelle-web`).
5. Prüfen: `http://<pi-ip>:8080`.

Updates später: Code auf `main` pushen, dann in Portainer **„Pull and redeploy"**. „Re-pull image“ ist nicht nötig,
das Image wird auf dem Pi gebaut.

### Port und HTTPS
Den Host-Port setzt die Stack-Variable `WEB_PORT` (Standard `8080`). Für HTTPS die Domain im Reverse-Proxy
oder Cloudflare-Tunnel des Pi auf `http://<pi-ip>:8080` zeigen lassen.

## Noch zu ergänzen

- **Zahlungs-Logos:** In `web/public/assets/payment/` liegen saubere SVG-Platzhalter. Für die offiziellen Marken-Logos (Visa, Mastercard, girocard, Apple Pay …) einfach die gleichnamigen SVG/PNG-Dateien ersetzen – Markenrichtlinien der Anbieter beachten.
- **Rechtstexte:** Impressum und Datenschutzerklärung vor dem Live-Gang vom Inhaber oder einer Fachperson prüfen lassen.

## Hinweise zum Datenschutz

- Schriften liegen auf dem eigenen Server – keine Verbindung zu Google Fonts.
- **Google Maps** lädt erst nach ausdrücklicher Einwilligung (Klick auf „Karte laden"). Erst dann wird eine Verbindung zu Google aufgebaut.
- Nur technisch notwendige Cookies; ein Hinweis-Banner informiert darüber.
- Diese Texte sind eine sorgfältige Vorlage, ersetzen aber **keine Rechtsberatung**. Vor dem Live-Gang idealerweise vom Inhaber/einem Fachkundigen prüfen lassen.
