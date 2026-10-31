Der **Entwurf** legt das Aussehen fest: Haltestellensymbole, Linienkategorien, Textvorlagen, Zeichenstile und Legendentexte. Du findest ihn im Reiter **Entwurf**. Jede Schaltfläche öffnet das Fenster *Entwurf* mit dem passenden Register (*Haltestellensymbol*, *Kategorien*, *Textvorlagen*, *Zeichenstile*, *Legendentexte*, *Astanmerkung*). Zwischen den Registern wechselst du oben im Fenster.
 
## Entwurf speichern und laden
 
- **Entwurf speichern** lädt den Entwurf als `entwurf.json` herunter.
- **Entwurf laden** übernimmt einen gespeicherten Entwurf in das aktuelle Projekt (Kategorien, Textvorlagen usw.).
- Im Assistenten kannst du beim Anlegen eines neuen Projekts ebenfalls einen Entwurf laden.
So bleiben mehrere Pläne optisch einheitlich.
 
## Haltestellensymbol
 
| Einstellung | Bedeutung |
| --- | --- |
| Größe | Klein, Mittel oder Groß |
| Kontur | Stärke der Umrandung (0 = keine) |
| Konturfarbe | Farbe der Umrandung |
| Füllung | Füllfarbe des Symbols |
| Verbindung aufgesplittet | Stärke und Farbe der dünnen Linie zwischen mehreren Standorten einer Haltestelle |
| Umrandung zeitweise | Konturfarbe bei zeitweise bedienten Halten |
 
## Kategorien
 
Eine Kategorie bestimmt, wie ein Linienabschnitt aussieht:
 
- **Name** (z. B. „Häufig bedient“, „Selten bedient“), er erscheint in der Legende
- **Stärke** der Linie
- **Strichart:** durchgezogen, gestrichelt oder gepunktet
Neue Kategorien legst du mit **Kategorie hinzufügen** an, **Löschen** entfernt eine (mindestens eine bleibt). Die Zuordnung erfolgt pro Abschnitt in der Linie, siehe [[Linien]]. Die Legende zeigt die Kategorien nach Stärke sortiert. Standard sind „Häufig bedient“ (Stärke 8) und „Selten bedient“ (Stärke 5, gestrichelt).
 
## Textvorlagen
 
Textvorlagen funktionieren wie Formatvorlagen in Word. Ändert man eine Vorlage, ändern sich alle Texte, die sie verwenden. Jede Vorlage hat **Schrift** (Name der Schriftart als Text), **Größe**, **Farbe** sowie **Fett**, **Kursiv** und **Unterstrichen**.
 
Mitgelieferte Vorlagen:
 
- Station normal
- Endstation
- Überschrift 1
- Überschrift 2
- Untertitel
- Normaler Text und Legende
- Übersetzung der Legendenüberschriften
- Gewässerbeschriftung
- Gebietsbeschriftung (Ländernamen)
- Text im Linienbadge
- Legendentext
- Pfeilspitzenbeschriftung
Mit **Neue Textvorlage…** legst du eine eigene Vorlage an (z. B. „Landesname groß“). Sie lässt sich für Beschriftungen von Zeichenobjekten und für freie Texte verwenden und mit **Löschen** wieder entfernen.
 
> Die Standardschrift ist *Segoe UI* mit Ersatzschrift *Arial*. Im Assistenten setzt das Feld *Schriftart* die Schrift für alle Vorlagen auf einmal. Schriften werden nicht in Exportdateien eingebettet, siehe [[Export]].
 
## Zeichenstile
 
Zeichenstile gelten für Zeichenobjekte wie Flüsse, Grenzen und Flächen (siehe [[Zeichnen und Texte|Zeichnen-und-Texte]]). Mitgeliefert sind *Fluss*, *Ländergrenze* und *Bahnstrecke (nicht bedient)*.
 
Jeder Stil hat Name, Farbe, Breite, Strichart und die Option **Fläche** (geschlossen und halbtransparent gefüllt). Mit **Zeichenstil hinzufügen** legst du weitere an.
 
## Legendentexte
 
Alle Beschriftungen der Legende lassen sich umbenennen: „Legende“, „Linienübersicht“, „Anmerkungen“, die Erklärungen der Haltestellensymbole (*plain*, *part*, *dirAll*, *dirSome*, *temp*) und die Kopplung (*zig*). Die Felder tragen diese internen Kürzel als Bezeichnung. Dazu kommen die **englischen Überschriften** („Key“, „List of lines“, „Notes“), die erscheinen, wenn im Plan die Option *Englische Überschriften* aktiv ist.
 
## Astanmerkung
 
Hier stellst du das Aussehen der Pfeile von Astanmerkungen ein: Strichstärke, Größe der Pfeilspitze, Abstand zur Linie und Farbe. Standardmäßig wird die Farbe der ersten Linie übernommen (*Farbe der ersten Linie übernehmen*).