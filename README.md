# Whoop Auswertung

Eine Web-App für den Datenexport aus der Whoop-App. Du lädst die ZIP-Datei hoch und bekommst Diagramme und Kennzahlen zu Recovery, HRV, Ruhepuls, Schlaf, Strain, Workouts und Journal. Claude schreibt dir dazu eine Auswertung und beantwortet Fragen zu deinen Daten. Das Design orientiert sich an Apple Health, mit hellem und dunklem Modus.

| Hell | Dunkel |
|---|---|
| ![Helle Ansicht mit Beispieldaten](docs/hell.png) | ![Dunkle Ansicht mit Beispieldaten](docs/dunkel.png) |

## Funktionen

- Upload per Drag & Drop: die komplette ZIP aus dem Whoop-Export oder einzelne CSV-Dateien, auf Englisch (`physiological_cycles.csv`, `sleeps.csv`, `workouts.csv`, `journal_entries.csv`) oder Deutsch (`physiologische_zyklen.csv`, `Schlaf.csv`, `Trainings.csv`, `logbuch_eintraege.csv`)
- Recovery-Ring für den letzten Tag mit Empfehlung (grün, gelb, rot)
- Kennzahlen für HRV, Ruhepuls, Schlaf und Strain, jeweils mit Vergleich zum Zeitraum davor
- Diagramme: Recovery pro Tag mit 7-Tage-Schnitt, HRV, Ruhepuls, Schlafphasen mit Schlafbedarf, Strain
- Vitalwerte mit Verlauf: Atemfrequenz, Blutsauerstoff, Hauttemperatur, Ø Herzfrequenz, Kalorien
- Schlaf-Details: Schlafleistung, Schlafbeständigkeit, Schlafdefizit, Zeit im Bett, Nickerchen
- Herzfrequenzzonen: Zeit in Zone 1 bis 5 über alle Workouts
- Recovery nach Wochentag
- Journal-Effekte: Recovery am Tag danach, je nachdem ob eine Frage mit Ja oder Nein beantwortet wurde
- Workouts nach Sportart mit Ø Herzfrequenz und Kalorien
- Zeitraum wählbar: 30 Tage, 90 Tage, 1 Jahr, alles
- Hell- und Dunkelmodus zum Umschalten, sonst folgt die App der Systemeinstellung
- Beispieldaten zum Ausprobieren ohne eigenen Export
- Highlights von Claude: Auswertung mit vier Erkenntnissen und Tipps
- Chat: Fragen zu den eigenen Daten stellen

## Whoop-Daten exportieren

1. In der Whoop-App unten rechts auf Mehr, dann App-Einstellungen und Datenexport.
2. Auf Export erstellen tippen. Whoop schickt nach ein paar Minuten eine Mail mit Download-Link.
3. Die ZIP-Datei herunterladen und in die App ziehen.

## Wo die App läuft

Die App ist eine einzelne Datei: `index.html`. Bibliotheken (Chart.js 4.4.1, PapaParse 5.4.1, JSZip 3.10.1) kommen von cdnjs.

- Als Claude-Artifact auf claude.ai läuft alles: Daten werden privat im eigenen Account gespeichert, und die Claude-Auswertung und der Chat funktionieren. Das nutzt die Artifact-Funktionen `db`, `user` und `sample`.
- Lokal im Browser oder über GitHub Pages funktionieren Upload, Diagramme und Beispieldaten. Die Daten werden dort aber nicht gespeichert, und die Claude-Funktionen zeigen nur einen Hinweis, dass Claude nicht verfügbar ist.

Die Verarbeitung der Daten passiert komplett im Browser. Die CSV-Dateien werden nirgendwo hochgeladen.

## Datenschutz im Repo

Die `.gitignore` schließt ZIP- und CSV-Dateien aus, damit kein eigener Whoop-Export aus Versehen im Repo landet.

## Hinweis

Die Auswertung ist keine medizinische Beratung. Wenn Werte auffällig sind, ärztlich abklären lassen.
