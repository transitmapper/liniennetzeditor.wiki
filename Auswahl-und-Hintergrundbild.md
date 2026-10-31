## Auswahlmodus
 
Der Auswahlmodus markiert und bearbeitet viele Elemente gleichzeitig. Du findest ihn im Reiter **Start** in der Gruppe *Auswahl*.
 
1. **Auswahlmodus** einschalten (die Schaltfläche ist dann hervorgehoben).
2. Mit gedrückter Maustaste einen Rahmen aufziehen oder ein einzelnes Element anklicken. Markiert werden Haltestellen (auch einzelne Standorte), freie Texte, Astanmerkungen und Zeichenobjekte. Zeichenobjekte werden nur gewählt, wenn sie nicht gesperrt sind und **vollständig** im Rahmen liegen.
3. Markierte Elemente ziehst du gemeinsam an eine neue Stelle.
4. **Esc** hebt die Markierung auf. Zum Verlassen schaltest du den Modus wieder aus.
| Schaltfläche | Funktion |
| --- | --- |
| **Löschen** | Entfernt alle markierten Elemente (Haltestellen werden auch aus den Linien entfernt) |
| **Exportieren** | Speichert die markierten Haltestellen mit den dazugehörigen Linienabschnitten als `auswahl.json` (nur aktiv, wenn Haltestellen markiert sind) |
| **Importieren** | Fügt eine solche Datei in das aktuelle Projekt ein |
 
Beim Importieren fragt der Editor nach der **Verschiebung in Spalten und Zeilen** (0 = an der alten Position). So kannst du Netzteile zwischen Projekten kopieren, etwa eine Stadtkarte in einen Landesplan. Mit dem Export werden nur Linienabschnitte übernommen, die mindestens zwei markierte Haltestellen verbinden. Verweise auf andere Linien („folgt Linie“) entfallen.
 
## Hintergrundbild (Pausvorlage)
 
Mit einem Hintergrundbild positionierst du Haltestellen grob nach einer Karte, etwa dem Umriss eines Bundeslandes. Du findest es im Reiter **Start** in der Gruppe *Hintergrund* über **Hintergrundbild…**.
 
1. **Bild laden…** und eine Bilddatei wählen.
2. Mit den Feldern einstellen:
   - **Deckkraft %** (Standard 35)
   - **Größe %** (100 = so breit wie der Plan)
   - **X (px)** und **Y (px)** für die Verschiebung
3. Haltestellen darauf platzieren.
Das Bild ist **nur eine Hilfe zum Abpausen**:
 
- Es erscheint **nicht** im Export.
- Es wird **nicht** in der Projektdatei gespeichert und ist nach dem Schließen oder Neuladen der Seite wieder weg.
- **Ersetzen** tauscht das Bild aus, **Entfernen** nimmt es weg.
Wenn das Bild im Plan erscheinen und gespeichert werden soll, nutze stattdessen **Bild einfügen…** im Reiter *Zeichnen*, siehe [[Zeichnen und Texte|Zeichnen-und-Texte]].
 