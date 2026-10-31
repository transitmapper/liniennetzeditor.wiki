Zwischen zwei aufeinanderfolgenden Haltestellen berechnet das Programm den Verlauf automatisch.
 
## Wie der Verlauf entsteht
 
- Liegen beide Punkte auf einer Achse oder genau diagonal, ist die Verbindung eine gerade Strecke.
- Andernfalls entsteht eine Kombination aus geraden Stücken und einem 45°-Stück. Der gerade Anteil wird auf beide Enden verteilt.
- An jedem Richtungswechsel wird die Ecke durch einen Kreisbogen ersetzt.
- Mehrere Linien auf demselben Rasterschritt werden mit festem Abstand nebeneinander geführt. Wechselt die Spur, entsteht ein 45°-Versatz mit Rundungen.
Die Position der Haltestellen ist deshalb das wichtigste Gestaltungsmittel. Verschiebst du eine Haltestelle um ein Kästchen, ändert sich der Verlauf oft deutlich.
 
## Verbindungsfenster
 
Ein Klick auf eine Verbindung im Plan öffnet ein Fenster mit Einstellungen für genau diese Verbindung. Der Titel zeigt die beiden Haltestellen.
 
> Ist eine Haltestelle ausgewählt und die Verbindung eine gerade Strecke mit nur einer Linie, setzt der Klick stattdessen die Haltestelle dorthin. Hebe die Auswahl dann mit `Esc` auf.
 
### Verlauf (nur bei schrägen Verbindungen)
 
- **Verlauf: schräg / rechtwinklig:** ein Klick wechselt zwischen 45°-Verlauf und 90°-Verlauf.
- **Knick umlegen:** schiebt den Knick auf die andere Seite. Die Schaltfläche erscheint nur, wenn es tatsächlich eine Alternative gibt.
### Linienbadges auf der Verbindung
 
**Linienbadges auf Verbindung** setzt die Icons aller Linien dieser Verbindung direkt auf die Strecke, ausgerichtet entlang des Verlaufs. Mit **◀** und **▶** verschiebst du sie entlang der Verbindung. **Linienbadges entfernen** nimmt sie wieder weg. Das hilft, wenn in einem Bündel unklar ist, welche Spur zu welcher Linie gehört.
 
### Reihenfolge der Linien
 
Teilen sich mehrere Linien die Verbindung, zeigt das Fenster ihre Reihenfolge in der angegebenen Richtung (A → B). Mit **▲** und **▼** verschiebst du eine Linie. **Automatisch** stellt die Standardreihenfolge wieder her, die Kreuzungen möglichst vermeidet. Die Reihenfolge wird über zusammenhängende Strecken konsistent gehalten.
 
### Kopplung (Flügelung)
 
Fahren zwei Linien teilweise zusammen und werden später getrennt, kannst du das als **Kopplung** darstellen. Für jedes Paar benachbarter Spuren gibt es **markieren** bzw. **entfernen**. Zwischen den Spuren erscheint ein Zickzack-Symbol. Mit **−** und **+** stellst du die Länge ein, mit **◀** und **▶** die Lage entlang der Verbindung. Die Legende erklärt das Symbol, sobald es im Plan vorkommt.
 
## Tipps
 
- Entsteht ein unschöner Knick, verschiebe zuerst die Haltestelle um ein Kästchen, bevor du die Verbindung einzeln anpasst.
- Mit **Wegpunkten** erzwingst du einen bestimmten Verlauf, siehe [[Haltestellen und Wegpunkte|Haltestellen-und-Wegpunkte]].
- Bei sehr dichten Bündeln hilft es, die Linienstärken (Kategorien) zu verkleinern.