# 🏐 Volleyball-Arena

Lernseite für die ganze Familie: Regeln und Schiri-Praxis bis zur D-Prüfung (DVV/NWVV) sowie Taktik zum Mitreden auf der Tribüne bei der SVG Lüneburg.

Eine einzige Datei (`index.html`), keine Anmeldung, läuft auf iPad, iPhone und Laptop.

## Online stellen (GitHub Pages)
1. `index.html` und diese `README.md` ins Repository hochladen (Add file → Upload files).
2. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
3. Nach 1–2 Minuten ist die Seite unter `https://<dein-name>.github.io/<repo-name>/` erreichbar.
4. Auf dem iPad in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Dann sieht sie aus wie eine App.

## Inhalte
- **Schiri:** Regelkunde (offizielle Regeln 2025–2028), Schiri-Praxis, Infos zur D-Prüfung im NWVV
- **Tribüne:** Positionen und warum „Diagonal“, 5:1-System, Wechsel-Taktik, Pipe, Aufschlagdruck und Float (Profi-Spezial)
- **Rotation:** alle 6 Rotationen mit Laufwegen, Positionsfehler-Trainer, selbst aufstellen
- **Quiz:** gemischt, nach Thema, Fehler-Training, Prüfung mit 50 Fragen in 40 Minuten; bei Fehlern direkt „Nachlesen“
- **Lückenübersicht:** pro Thema, wie viel schon sitzt – mit Nachlesen und Üben
- **Lernkarten:** Handzeichen mit Bildern (in beide Richtungen), Begriffe, Zahlen & Maße
- **Handzeichen-Bildtafel:** alle Schiri- und Linienrichter-Zeichen als (bewegte) Figuren
- **Profile & Rangliste:** jeder mit eigenem Level, XP und Fehlerliste

## Neue Saison – Kader austauschen
Entweder in der App: Profil-Knopf oben rechts → „SVG-Kader“ → Zeilen ändern → speichern (gilt dann nur auf diesem Gerät).
Oder für alle Geräte: In `index.html` den Block `DEFAULT_KADER` ändern (eine Zeile pro Spieler: Rolle, Nummer, Name).

## Automatisch speichern (alle Geräte gleich)
Die Profile können in einem **privaten** GitHub-Repository gespeichert werden (Datei `arena.json`). Der Schlüssel steht nur auf den eingerichteten Geräten, nie in dieser öffentlichen Seite.

**Einmalig einrichten:**
1. Neues Repository anlegen: Name `VolleyballArena-Daten`, **Private**, Haken bei „Add a README file“.
2. Schlüssel erstellen: github.com → Profilbild → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
   - Token name: `Volleyball-Arena`
   - Expiration: so lang wie möglich (z. B. 1 Jahr)
   - Repository access: **Only select repositories** → `VolleyballArena-Daten`
   - Permissions → Repository permissions → **Contents: Read and write**
   - Generate token → den Schlüssel (`github_pat_…`) kopieren
3. In der Arena: Profil-Knopf oben rechts → „☁️ Automatisch speichern“ → Schlüssel einfügen → Verbinden.
4. Weitere Geräte: dort „📲 Weiteres Gerät einrichten“ → Link per AirDrop schicken und auf dem anderen Gerät öffnen. Den Link nur innerhalb der Familie weitergeben.

Läuft der Schlüssel ab, zeigt die Arena ⚠️ an. Dann einen neuen Schlüssel erstellen, auf einem Gerät „Trennen“ und neu verbinden, und den neuen Einrichtungs-Link an die anderen Geräte schicken.

## Hinweise
- Profile und Fortschritt werden im Browser des jeweiligen Geräts gespeichert. Mit „📲 Auf anderes Gerät“ schickst du ein Profil per Link (AirDrop, Nachricht) auf ein anderes Gerät. Gibt es dort schon ein Profil mit dem Namen, wird zusammengeführt – nichts geht verloren.
- Die Rangliste vergleicht die Profile auf demselben Gerät.
- Prüfungsangaben laut NWVV-Lehrgangsleitfaden und Schiedsrichterordnung (Stand 01.07.2026). Maßgeblich ist die Ausschreibung des Lehrgangs in SAMS.
