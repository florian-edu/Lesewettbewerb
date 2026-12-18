# Vorlesewettbewerb – Bewertung per QR-Code

Die ganze App steckt in `index.html`.

## Auf GitHub Pages veröffentlichen

1. Auf github.com anmelden und ein neues **öffentliches** Repository anlegen, z. B. `vorlesewettbewerb`.
2. **Add file → Upload files**: `index.html` (und diese README) hineinziehen, dann **Commit changes**.
3. **Settings → Pages**: bei „Branch“ `main` und `/ (root)` wählen, dann **Save**.
4. Nach wenigen Minuten ist die App unter `https://DEIN-NAME.github.io/vorlesewettbewerb/` erreichbar.

## Ablauf im Unterricht

1. Adresse am Lehrkraft-Gerät öffnen, Anzahl der Abstimmenden und der Vorträge wählen, Sitzung starten.
2. Den QR-Code zeigen. Einmal scannen genügt für alle Vorträge.
3. Nach dem Vortrag **Abstimmung starten**, danach **Weiter zu Vortrag …**. Die Handys wechseln automatisch mit.
4. Unter **Ergebnisse** stehen Durchschnitte, Punktesummen und Plätze, auch als Datei für Excel.

Die Lehrkraft-Seite muss während der Abstimmung geöffnet bleiben. Nach versehentlichem Schließen: Adresse im selben Browser öffnen und **Fortsetzen** wählen.

## Datenschutz und Technik

- Namen werden nicht abgefragt. Jedes Handy bekommt eine zufällige Kennung, damit es pro Vortrag nur einmal zählt.
- Die Ergebnisse liegen nur im Browser der Lehrkraft. **Sitzung löschen** entfernt sie.
- Die Stimmen laufen verschlüsselt (AES-GCM) über öffentliche MQTT-Server. Der Schlüssel steckt nur im QR-Code. Die Serverbetreiber sehen technisch bedingt IP-Adressen, ebenso GitHub beim Laden der Seite.
- Die öffentlichen Server sind kostenlos und ohne Verfügbarkeitsgarantie. Es genügt, wenn einer erreichbar ist. Eigene Server lassen sich in `index.html` unter `SERVER` eintragen.
- Kriterien und Texte stehen in `index.html` unter `KRITERIEN`.

## Enthaltene Bibliotheken

MQTT.js (MIT), qrcode-generator (MIT), Schrift Atkinson Hyperlegible (Braille Institute).
