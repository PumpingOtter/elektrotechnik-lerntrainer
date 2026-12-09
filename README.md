# Elektrotechnik Lerntrainer

Kleine responsive Lern-Web-App mit 42 Lernkarten aus der PDF „Grundlagen der Elektrotechnik – Einfache elektrische Netzwerke“.

## Funktionen
- Lernkarten mit Antwort aufdecken und Selbstbewertung
- Kategorienfilter und Zufallsreihenfolge
- Prüfungsmodus mit 10 zufälligen Multiple-Choice-Fragen
- Formelsammlung
- Statistik und Lernhistorie
- Speicherung des Lernstands per `localStorage` im Browser

## Lokal starten
Da die Lernkarten als JSON geladen werden, muss die Seite über einen kleinen Webserver geöffnet werden (nicht per Doppelklick auf `index.html`).

Mit Python:
```bash
python -m http.server 8000
```
Dann im Browser `http://localhost:8000` öffnen.

## Auf GitHub Pages veröffentlichen
1. Neues GitHub-Repository erstellen, z. B. `elektrotechnik-lerntrainer`.
2. Alle Dateien und Ordner aus diesem Projekt hochladen.
3. Im Repository **Settings → Pages** öffnen.
4. Bei **Build and deployment** `Deploy from a branch` wählen.
5. Branch `main`, Ordner `/ (root)` auswählen und speichern.
6. Nach dem Deployment die angezeigte Pages-Adresse öffnen.

## Daten und Datenschutz
Die Lernkarten stehen in `data/lernkarten.json`. Du kannst sie dort bearbeiten oder ergänzen.
Bewertungen und Lernhistorie werden nur lokal im Browser des jeweiligen Geräts gespeichert. Sie werden nicht automatisch zwischen Geräten synchronisiert. Beim Löschen der Browserdaten kann dieser Lernstand verloren gehen.

## Hinweis
Die Inhalte und Formeln orientieren sich an den bereitgestellten Vorlesungsunterlagen. Die Formelsammlung ist eine kompakte Auswahl der dort behandelten Beziehungen.
