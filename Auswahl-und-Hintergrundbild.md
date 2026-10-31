<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>Auswahlmodus</h2>
<p>Der Auswahlmodus markiert und bearbeitet viele Elemente gleichzeitig. Du findest ihn im Reiter <strong>Start</strong> in der Gruppe <em>Auswahl</em>.</p>
<ol>
<li><strong>Auswahlmodus</strong> einschalten (die Schaltfläche ist dann hervorgehoben).</li>
<li>Mit gedrückter Maustaste einen Rahmen aufziehen oder ein einzelnes Element anklicken. Markiert werden Haltestellen (auch einzelne Standorte), freie Texte, Astanmerkungen und Zeichenobjekte. Zeichenobjekte werden nur gewählt, wenn sie nicht gesperrt sind und <strong>vollständig</strong> im Rahmen liegen.</li>
<li>Markierte Elemente ziehst du gemeinsam an eine neue Stelle.</li>
<li><strong>Esc</strong> hebt die Markierung auf. Zum Verlassen schaltest du den Modus wieder aus.</li>
</ol>

Schaltfläche | Funktion
-- | --
Löschen | Entfernt alle markierten Elemente (Haltestellen werden auch aus den Linien entfernt)
Exportieren | Speichert die markierten Haltestellen mit den dazugehörigen Linienabschnitten als auswahl.json (nur aktiv, wenn Haltestellen markiert sind)
Importieren | Fügt eine solche Datei in das aktuelle Projekt ein


<p>Beim Importieren fragt der Editor nach der <strong>Verschiebung in Spalten und Zeilen</strong> (0 = an der alten Position). So kannst du Netzteile zwischen Projekten kopieren, etwa eine Stadtkarte in einen Landesplan. Mit dem Export werden nur Linienabschnitte übernommen, die mindestens zwei markierte Haltestellen verbinden. Verweise auf andere Linien („folgt Linie“) entfallen.</p>
<h2>Hintergrundbild (Pausvorlage)</h2>
<p>Mit einem Hintergrundbild positionierst du Haltestellen grob nach einer Karte, etwa dem Umriss eines Bundeslandes. Du findest es im Reiter <strong>Start</strong> in der Gruppe <em>Hintergrund</em> über <strong>Hintergrundbild…</strong>.</p>
<ol>
<li><strong>Bild laden…</strong> und eine Bilddatei wählen.</li>
<li>Mit den Feldern einstellen:
<ul>
<li><strong>Deckkraft %</strong> (Standard 35)</li>
<li><strong>Größe %</strong> (100 = so breit wie der Plan)</li>
<li><strong>X (px)</strong> und <strong>Y (px)</strong> für die Verschiebung</li>
</ul>
</li>
<li>Haltestellen darauf platzieren.</li>
</ol>
<p>Das Bild ist <strong>nur eine Hilfe zum Abpausen</strong>:</p>
<ul>
<li>Es erscheint <strong>nicht</strong> im Export.</li>
<li>Es wird <strong>nicht</strong> in der Projektdatei gespeichert und ist nach dem Schließen oder Neuladen der Seite wieder weg.</li>
<li><strong>Ersetzen</strong> tauscht das Bild aus, <strong>Entfernen</strong> nimmt es weg.</li>
</ul>
<p>Wenn das Bild im Plan erscheinen und gespeichert werden soll, nutze stattdessen <strong>Bild einfügen…</strong> im Reiter <em>Zeichnen</em>, siehe [[Zeichnen und Texte|Zeichnen-und-Texte]].</p></body></html><!--EndFragment-->
</body>
</html>