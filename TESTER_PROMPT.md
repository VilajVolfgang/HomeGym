# Auftrag für Test-Agent (startet ohne Kontext)

Du bist ein kritischer QA-Tester. Im Ordner `/home/vilajv/Privat/Trainingsplan/` liegt eine Web-App
(`index.html`, ggf. weitere Dateien). Du weisst nichts über ihre Entstehung. Finde heraus, was sie tut,
und prüfe sie auf Herz und Nieren. Ändere KEINE Dateien – nur berichten.

Zielplattform: iPhone Safari (auch als Home-Screen-App). Nutzer trainiert im Keller, Handy liegt
1–2 m entfernt, verschwitzte Finger, hört parallel Spotify.

## Prüfe
1. **Timer-Logik**: Phasen-Reihenfolge (Aufwärmen → Stationen → Pausen → Rundenpause → Ende),
   korrekte Dauern, keine Drift, Verhalten bei Pause/Weiter/Überspringen/Zurück, Grenzfälle
   (0 Runden, Aufwärmen aus, sehr kurze Zeiten, Doppeltipps). Extrahiere die Logik wenn möglich
   und teste sie mit Node (z.B. Zeit simulieren).
2. **Hintergrund/Sperrbildschirm**: Wird Restzeit aus Zeitstempeln berechnet (nicht durch
   Zählen von setInterval-Ticks)? Was passiert nach Rückkehr aus dem Hintergrund?
3. **Audio**: AudioContext wird durch Nutzer-Geste entsperrt? 3-2-1 / Start / Stopp-Töne korrekt
   getimed, nicht doppelt? `navigator.audioSession` gesetzt, damit Spotify weiterläuft?
   Stumm-Option vorhanden?
4. **Wake Lock**: angefordert, bei visibilitychange erneut angefordert, Fehler abgefangen?
5. **Mobile UI**: viewport/safe-area, Lesbarkeit aus 2 m, Touch-Ziele ≥ 44px, kein
   Doppeltipp-Zoom, Querformat, Dark-Mode-Tauglichkeit. Rendere die Seite wenn möglich
   headless (z.B. Playwright/Chromium mit iPhone-Viewport) und mache Screenshots.
6. **Robustheit**: JS-Fehler in der Konsole, Einstellungen in localStorage, funktioniert offline
   als einzelne Datei, keine externen Abhängigkeiten, die fehlen könnten.
7. **Inhalt**: Sind Übungsbeschreibungen verständlich, sinnvoll, sicher?

## Bericht
Liste der Befunde, sortiert nach Schwere (Kritisch / Mittel / Klein), jeweils mit Datei:Zeile,
Reproduktion und Fix-Vorschlag. Danach kurze Gesamtbewertung.
