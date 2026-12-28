# Keller-Zirkel – Anleitung

## Dateien
- `index.html` – die komplette App
- `icon-180.png` – App-Symbol für den Home-Bildschirm
- `sw.js` – sorgt dafür, dass die App auch ohne WLAN im Keller läuft

## Auf das iPhone bringen (einmalig, ca. 5 Minuten)

**Warum nicht direkt aus iCloud?** Öffnet man eine HTML-Datei in der Dateien-App,
zeigt das iPhone nur eine Vorschau ohne Timer und Töne. iCloud eignet sich deshalb
gut als **Ablage/Backup**, aber zum Laufen braucht die App eine Internetadresse (HTTPS).

### Variante A: Netlify Drop (am einfachsten, gratis)
1. Am Computer https://app.netlify.com/drop öffnen und ein kostenloses Konto anlegen.
2. Den **ganzen Ordner** (mit `index.html`, `icon-180.png`, `sw.js`) ins Fenster ziehen.
3. Netlify zeigt eine Adresse wie `https://xyz-123.netlify.app`. Unter „Site settings“
   kann man den Namen ändern, z. B. `keller-zirkel.netlify.app`.
4. Die Adresse auf dem iPhone in **Safari** öffnen.
5. Auf **Teilen** (Quadrat mit Pfeil) tippen, dann **„Zum Home-Bildschirm“**.
6. Jetzt gibt es ein App-Symbol. Nach dem ersten Öffnen funktioniert die App auch offline.

**Update:** Bei Netlify unter „Deploys“ den Ordner erneut hineinziehen.
In `sw.js` dabei die Versionsnummer (`v1` → `v2`) erhöhen.

### Variante B: GitHub Pages (gratis, dauerhaft)
Neues Repository anlegen, die 3 Dateien hochladen, dann unter Settings → Pages
„Deploy from branch: main“ wählen. Die Adresse lautet `https://<name>.github.io/<repo>/`.

## Beim Training
- **Lautlos-Schalter aus.** Sonst sind die Pieptöne stumm (Spotify läuft trotzdem).
- Spotify starten, dann die App öffnen und auf **Training starten** tippen.
  Die Töne mischen sich über die Musik.
- Der Bildschirm bleibt während des Trainings an. Nicht sperren, sonst stoppen die Töne.
  Die Zeit läuft trotzdem korrekt weiter.
- Wurde die App geschlossen, bietet die Startseite **„Fortsetzen“** an.
- Die Sprachansage ist optional, weil sie Spotify kurz leiser machen kann.

## Töne
| Ton | Bedeutung |
|---|---|
| 3 kurze Pieps | 3-2-1 bis zum nächsten Wechsel |
| langer hoher Ton | Los! Übung beginnt |
| zwei tiefe Töne | Stopp, Pause |
| 3 schnelle Pieps | Seite / Bein wechseln (Halbzeit bei einseitigen Übungen) |
| Melodie | Training fertig |
