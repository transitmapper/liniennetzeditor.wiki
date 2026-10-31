Mit dem CSV-Import legst du viele Haltestellen oder Linien auf einmal an, statt sie einzeln einzutippen. Das ist besonders bei großen Netzen mit Hunderten Haltestellen nützlich.
 
Zu finden unter **Netz → Werkzeuge → CSV…** mit den Einträgen *Importieren*, *Haltestellen exportieren* und *Linien exportieren*.
 
## Allgemeines
 
- Trennzeichen: Semikolon `;` (Komma wird beim Import ebenfalls erkannt, wenn die Datei kein Semikolon enthält)
- Kodierung: UTF-8. Der Export enthält eine Markierung (BOM), damit Excel Umlaute richtig anzeigt.
- Die **erste Zeile** ist die Kopfzeile. Sie bestimmt, ob Haltestellen oder Linien erwartet werden (Groß- und Kleinschreibung egal): beginnt sie mit `Name`, sind es Haltestellen, beginnt sie mit `Linie`, sind es Linien.
- Nach dem Import meldet der Editor „n Zeilen importiert.“. Bei anderen Kopfzeilen erscheint der Hinweis auf das erwartete Format.
- Existiert eine Haltestelle mit gleichem Namen schon, wird sie aktualisiert und nicht doppelt angelegt.
- Der Import ist ein Schritt für *Rückgängig*.
## Haltestellen
 
Kopfzeile beginnt mit `Name`. Die Spaltenreihenfolge nach `Name` darf variieren, die Spalten werden über ihre Überschrift erkannt.
 
| Spalte | Bedeutung | Pflicht |
| --- | --- | --- |
| `Name` | Name der Haltestelle (muss die erste Spalte sein) | ja |
| `Spalte` | Rasterposition horizontal | nein |
| `Zeile` | Rasterposition vertikal | nein |
| `Beschriftung` | Lage des Namens: `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW` | nein |
| `Wegpunkt` | `1` = Wegpunkt | nein |
 
Beispiel:
 
```csv
Name;Spalte;Zeile;Beschriftung;Wegpunkt
Erfurt;20;12;N;0
Weimar;26;12;N;0
Jena;32;8;E;0
Knick Ost;29;10;E;1
```
 
Fehlen `Spalte` und `Zeile` (oder sind sie leer), wird die Haltestelle ohne Position angelegt. Du kannst sie danach im Editor platzieren.
 
## Linien
 
Kopfzeile beginnt mit `Linie`.
 
| Spalte | Bedeutung |
| --- | --- |
| `Linie` | Name der Linie |
| `Farbe` | Hex-Farbe mit sechs Stellen, z. B. `#d62828`. Fehlt sie oder ist sie ungültig, wird eine Farbe aus der Palette gewählt. |
| `Verlauf` | Haltestellennamen in Reihenfolge, getrennt durch `\|` |
 
Beispiel:
 
```csv
Linie;Farbe;Verlauf
RE 1;#d62828;Nordhausen|Sondershausen|Erfurt|Weimar|Jena
RE 2;#1d6fb8;Eisenach|Gotha|Erfurt|Weimar|Jena
```
 
Unbekannte Haltestellennamen im Verlauf werden dabei automatisch angelegt (ohne Position). Jede Linie wird mit einem Stamm, der Pillenform und der ersten Kategorie importiert. Äste, Kategorien, Durchfahrten und weitere Optionen ergänzt du im Editor.
 
> Der Export der Linien enthält nur den **Stamm** (erster Abschnitt) jeder Linie. Äste, Durchfahrten und Kategorien gehen dabei nicht in die CSV ein. Für vollständige Sicherungen nutze die Projektdatei (`.json`).
 
## Empfohlener Ablauf bei großen Netzen
 
1. Haltestellenliste (Name, Spalte, Zeile) in Excel pflegen und als CSV speichern, dann importieren
2. Linien als CSV importieren
3. Im Editor Äste, Kategorien, Durchfahrten und Beschriftungen ergänzen
4. Über *Labels automatisch* Beschriftungsrichtungen vorschlagen lassen
5. Positionen später über den CSV-Export der Haltestellen gesammelt sichern oder in Excel weiterbearbeiten
 