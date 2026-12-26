# Historical-Finder

1000 historische Persönlichkeiten per Wischen entdecken: rechts öffnet den Wikipedia-Artikel, links geht weiter. Verfügbar auf Deutsch, Englisch, Französisch und Spanisch.

Statische Fassung des Abschlussprojekts zu CS50 SQL von Felix Staacke. Das Original nutzt SQLite mit einem kleinen Python-Server, diese Fassung läuft ohne Server auf GitHub Pages.

## Aufbau

| Original | Hier |
| --- | --- |
| Tabelle in `history.db` | `data/<tabelle>.json` |
| Übersetzungstabelle (`person_translations` …) | `data/<sprache>/<tabelle>.json` |
| Views `place_names` und `deck`, Abfragen aus `app.py` | `getPeople()` in `index.html` |
| Match-Fenster mit Chat-Vorschau | entfällt, ein Match öffnet nur den Wikipedia-Artikel |
| Tabelle `swipes` | `localStorage` im Browser (`historical-finder.swipes`) |

Jede JSON-Datei enthält `columns` und `rows`, also genau die Spalten und Zeilen der Tabelle. Schlüssel und Fremdschlüssel sind dieselben wie in der Datenbank. Geladen wird nur die gewählte Sprache.

## Lokal starten

```
python -m http.server
```

Danach <http://localhost:8000> öffnen. Ein Doppelklick auf `index.html` reicht nicht, weil Browser dann keine JSON-Dateien laden.

## Daten

* Personen 1–100 stammen unverändert aus der ursprünglichen Datenbank, samt geprüften Zitaten.
* Personen 101–1000 (Stand 26.12.2026) stammen aus Wikipedia: Lebensdaten und Orte aus den „Personendaten“ der deutschen Fassung, Texte gekürzt aus der jeweiligen Sprachfassung (CC BY-SA), Bilder von Wikimedia Commons. Die Tätigkeiten sind von Hand zugeordnet.
* Zitate: 842 der 1000 Personen haben eins. Nur bei den übrigen 158 steht auf der Karte der Anfang des Steckbriefs, weil in Wikipedia kein brauchbares eigenes Zitat zu finden war.
* Die Zitate der Personen 101–1000 beruhen auf Fundstellen in Wikipedia-Artikeln (meist im Artikel der Person, in einer der vier Sprachen). Auslassungen sind mit „…“ markiert, die Fassungen in den anderen Sprachen sind eigene Übersetzungen. Legenden und unsichere Aussprüche tragen in der Quelle den Zusatz „zugeschrieben“ oder „überliefert“.
* Nur ungefähr bekannte Jahre („um 570 v. Chr.“) sind `null` und erscheinen als „?“.
* Länder sind heutige Staaten.
