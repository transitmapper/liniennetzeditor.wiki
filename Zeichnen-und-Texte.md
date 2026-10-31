Im Reiter **Zeichnen** legst du Hintergrundelemente und freie Beschriftungen an. Die Werkzeugleiste hat drei Gruppen: *Zeichnen*, *Einfügen* und *Bearbeiten*.
 
## Zeichenobjekte (Flüsse, Grenzen, Flächen)
 
1. Wähle in der Gruppe *Zeichnen* einen **Zeichenstil** (z. B. „Fluss“).
2. Klicke auf **Zeichnen**.
3. Klicke nacheinander die Rasterpunkte an, durch die das Objekt laufen soll.
4. Beende mit **Fertig**, per **Doppelklick** oder mit **Esc**. Ein Objekt mit weniger als zwei Punkten wird verworfen.
Das Objekt wird mit gerundeten Knicken gezeichnet. Ist der Stil als **Fläche** definiert, wird der Linienzug geschlossen und halbtransparent gefüllt.
 
### Objekt bearbeiten
 
Klicke das Objekt im Plan an, oder wähle es in der Gruppe *Bearbeiten* aus der Liste und klicke auf **Eigenschaften…**. Auf dem Objekt erscheinen Griffpunkte, die du ziehst. **Alt + Klick** auf einen Punkt löscht ihn.
 
| Einstellung | Bedeutung |
| --- | --- |
| Stil | Anderen Zeichenstil zuweisen |
| Strichart | Laut Stil, durchgezogen, gestrichelt oder gepunktet |
| Pfeil am Ende | Pfeilspitze am letzten Punkt, optional mit mehrzeiliger Beschriftung und Lage (acht Richtungen) |
| nur 0°/45°/90° | Neue und verschobene Punkte rasten auf diese Winkel ein |
| In den Hintergrund | Zeichnet das Objekt hinter allen anderen Zeichenobjekten |
| Nicht in der Legende | Der Stil erscheint dann nicht wegen dieses Objekts in der Legende |
| Weiterzeichnen | Setzt das Zeichnen am Ende fort |
| Letzten Punkt löschen | Entfernt den letzten Punkt |
| Löschen | Entfernt das Objekt |
 
Gleichzeitig kannst du **alle Flächen in den Hintergrund** legen: Plan-Einstellungen, Option *Alle Flächen in den Hintergrund*.
 
### Beschriftungen entlang eines Objekts
 
Mit **Beschriftung hinzufügen** erhält ein Objekt einen Namen (z. B. Flussname). Du kannst mehrere Beschriftungen anlegen.
 
| Einstellung | Bedeutung |
| --- | --- |
| Vorlage | Textvorlage, z. B. Gewässer- oder Gebietsbeschriftung |
| Lage | *auf der Linie*, *rechts* oder *links* in Zeichenrichtung, oder *Mitte der Fläche* (bei Flächen) |
| Startposition | Position entlang des Objekts in Prozent der Länge |
| Wiederholen alle … Kästchen | Wiederholt die Beschriftung in gleichmäßigem Abstand; 0 = einmal |
| Drehung | Nur bei *Mitte der Fläche* |
 
### Objekte sperren
 
Das Häkchen **sperren** macht alle Zeichenobjekte unveränderlich und nicht mehr anklickbar. So verschiebst du beim Arbeiten am Netz nichts versehentlich. Beim Starten einer neuen Zeichnung wird die Sperre automatisch aufgehoben.
 
## Freie Texte
 
**Freier Text** (Gruppe *Einfügen*) legt einen Text in der Mitte des Plans an und öffnet die Eigenschaften:
 
- **Text** und **Drehung** (Grad)
- **Vorlage** (z. B. Überschrift, Gewässer, Gebiet oder eigene Vorlagen)
- **Fett** und **Rechtsbündig**
- Verschieben per Ziehen im Plan (bei ausgewähltem Text erscheint ein blauer Punkt am Ankerpunkt)
## Astanmerkungen
 
Eine **Astanmerkung** erklärt einen Abschnitt, etwa „Nur Mo–Fr“. Sie besteht aus einem oder mehreren Linienbadges, einem Text und einem Pfeil. Die Schaltfläche ist nur aktiv, wenn es mindestens eine Linie gibt.
 
- Gib den **Text** ein und füge mit **Linienbadge hinzufügen** weitere Linien hinzu. Mit **×** entfernst du Badges.
- Ziehe den **Ankerpunkt** (gefüllter Kreis) an die gewünschte Stelle und die **Pfeilspitze** (heller Kreis) zur betroffenen Strecke.
- Aussehen des Pfeils: Reiter *Entwurf → Astanmerkung*.
## Bilder
 
**Bild einfügen…** übernimmt eine Bilddatei (z. B. ein Logo oder eine Kartenskizze) in den Plan. Das Bild wird in der **Projektdatei gespeichert** und in SVG, PNG und PDF exportiert. Große Bilder machen die Projektdatei entsprechend größer.
 
| Einstellung | Bedeutung |
| --- | --- |
| X, Y | Position in Kästchen |
| Breite, Höhe | Größe in Kästchen |
| Seitenverhältnis frei | Aus: Höhe folgt der Breite. An: Breite und Höhe unabhängig. |
| Deckkraft % | Durchsichtigkeit |
| Ebene | *Hintergrund* (hinter dem Netz) oder *Vordergrund* (vor dem Netz) |
 
Im Plan verschiebt der **blaue Punkt** oben links das Bild, der **weiße Punkt** unten rechts ändert die Größe.
 
Wenn du ein Bild nur zum Abpausen brauchst, nimm stattdessen das [[Hintergrundbild|Auswahl-und-Hintergrundbild]].
 
## Reihenfolge der Ebenen
 
Von hinten nach vorn zeichnet das Programm: Bilder (Hintergrund), Zeichenobjekte, Linien, Kopplung, Verbindungs-Badges, Haltestellen, Bilder (Vordergrund), freie Texte und Astanmerkungen, Titel und Legende.
 