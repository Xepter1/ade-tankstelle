# Tankstelle Stettner – Website

Website für die **Tankstelle Stettner**, Sterneck 4, 84428 Buchbach.
Aufgebaut als schlanke statische Seite (nginx) + kleines Node-Backend für das Kontaktformular, paketiert in Docker – ideal für den Betrieb auf einem Raspberry Pi 5.

## Aufbau

```
.
├── docker-compose.yml      # orchestriert beide Container
├── .env.example            # Vorlage für SMTP-Zugangsdaten  → nach .env kopieren
├── web/                    # statische Website (nginx)
│   ├── Dockerfile
│   ├── nginx.conf          # serviert Seite + Reverse-Proxy /api/ → api:3000
│   └── public/             # alle Inhalte: HTML, CSS, JS, Assets
│       ├── index.html              # Onepager: alle Sektionen inkl. Über uns, Dokumente, Kontakt
│       ├── impressum.html
│       ├── datenschutz.html
│       ├── css/ js/ assets/ downloads/
└── api/                    # Kontaktformular-Backend (Node + nodemailer)
    ├── Dockerfile
    ├── server.js
    └── package.json
```

## Inhalte der Seite

Eine durchgehende Startseite (Onepager) mit: Hero · Kraftstoffe · Preis-Link zu clever-tanken · Zahlungsmethoden · Serviceleistungen · Über uns (Geschichte + Bildergalerie) · Dokumente/Transponder (Downloads) · Kontakt (Formular + Google-Maps-Einbindung). Dazu **Impressum** und **Datenschutzerklärung** als eigene Seiten, plus Cookie-Hinweis. Die früheren Unterseiten `/ueber-uns`, `/dokumente`, `/kontakt` leiten per 301 auf die Abschnitte um.

## Schnellstart (auf dem Raspberry Pi 5)

```bash
# 1. SMTP-Zugangsdaten hinterlegen
cp .env.example .env
nano .env          # echte Werte des Mailpostfachs eintragen

# 2. Bauen & starten
docker compose up -d --build

# Seite läuft danach auf:  http://<pi-ip>:8080
```

Stoppen: `docker compose down` · Logs: `docker compose logs -f`

> Die Images basieren auf `node:24-alpine` und `nginx:stable-alpine` und bauen direkt für arm64 auf dem Pi.

## Deployment über Portainer (Git-Stack)

1. **Portainer → Stacks → Add stack**, Name z. B. `tankstelle`, Build method **Repository**.
2. Repository-URL `https://github.com/Xepter1/ade-tankstelle`, Reference `refs/heads/main`,
   Compose path `docker-compose.yml`. Authentication bleibt aus, solange das Repo öffentlich ist
   (bei einem privaten Repo: GitHub-Token mit „Contents: Read-only“).
3. Unter **Environment variables** die SMTP-Werte setzen (Namen wie in `.env.example`):
   `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`, `MAIL_TO`
   (optional `WEB_PORT`, Standard 8080). Ohne SMTP-Werte läuft die Seite auch, nur ohne Formular.
4. **Deploy the stack** – Portainer klont das Repo und baut beide Images auf dem Pi
   (Container `tankstelle-web` und `tankstelle-api`, der erste Build dauert ein paar Minuten).
5. Prüfen: `http://<pi-ip>:8080` und `http://<pi-ip>:8080/api/health`.

Updates später: Code auf `main` pushen, dann in Portainer **„Pull and redeploy"**. „Re-pull image“ ist nicht nötig,
die Images werden auf dem Pi gebaut.

## Konfiguration

### Kontaktformular (Pflicht für den Mailversand)
Trage in `.env` die Zugangsdaten des Postfachs ein (Vorlage: `.env.example`):
`SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`, `MAIL_TO`.
Das Formular erscheint auf der Website erst, wenn sich die API erfolgreich am SMTP-Server angemeldet hat. Ohne gültige SMTP-Daten sieht man stattdessen die Buttons „E-Mail schreiben“ und Telefon – die Seite bleibt also nie mit einem kaputten Formular online.
Test: `curl http://<pi-ip>:8080/api/health` → `{"status":"ok","mail":true}` (`mail:false` = SMTP-Daten fehlen/falsch, siehe `docker compose logs api`).

**Wichtig:** Das Formular überträgt persönliche Daten – die Seite muss deshalb per **HTTPS** erreichbar sein (z. B. über den Reverse-Proxy auf dem Pi). Die Datenschutzerklärung geht davon aus.

### Port ändern
Den Host-Port setzt die Stack-Variable `WEB_PORT` (Standard `8080`). Für HTTPS die Domain im Reverse-Proxy
oder Cloudflare-Tunnel des Pi auf `http://<pi-ip>:8080` zeigen lassen.

## Noch zu ergänzen

- **Zahlungs-Logos:** In `web/public/assets/payment/` liegen saubere SVG-Platzhalter. Für die offiziellen Marken-Logos (Visa, Mastercard, girocard, Apple Pay …) einfach die gleichnamigen SVG/PNG-Dateien ersetzen – Markenrichtlinien der Anbieter beachten.
- **Rechtstexte:** Impressum und Datenschutzerklärung vor dem Live-Gang vom Inhaber oder einer Fachperson prüfen lassen.

## Hinweise zum Datenschutz

- Es werden **keine externen Schriftarten** geladen (System-Fonts) – keine Verbindung zu Google Fonts.
- **Google Maps** lädt erst nach ausdrücklicher Einwilligung (Klick auf „Karte laden"). Erst dann wird eine Verbindung zu Google aufgebaut.
- Nur technisch notwendige Cookies; ein Hinweis-Banner informiert darüber.
- Diese Texte sind eine sorgfältige Vorlage, ersetzen aber **keine Rechtsberatung**. Vor dem Live-Gang idealerweise vom Inhaber/einem Fachkundigen prüfen lassen.
