<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Haltestellen und Wegpunkte</h1>
<h2>Haltestellen anlegen und platzieren</h2>
<p>Im Reiter <strong>Netz</strong> öffnet <strong>Haltestellen…</strong> das gleichnamige Fenster. Es schwebt am rechten Rand, du kannst also gleichzeitig im Plan klicken.</p>
<ol>
<li>Name in das Feld <em>Neuer Name</em> eintippen</li>
<li><strong>Haltestelle</strong> (oder <strong>Wegpunkt</strong>) klicken. Der neue Eintrag ist ausgewählt.</li>
<li>Auf eine freie Stelle der Zeichenfläche klicken. Die Haltestelle rastet am Raster ein.</li>
</ol>
<p>Ohne Namen heißt die neue Haltestelle „Neue Haltestelle“ bzw. „Wegpunkt“.</p>
<p><strong>Eine vorhandene Haltestelle wählen:</strong></p>
<ul>
<li>im Fenster über <em>Haltestelle wählen</em> (alphabetisch, nicht gesetzte Haltestellen sind markiert), oder</li>
<li>im Reiter <em>Netz</em> über das Feld <em>Zum Platzieren wählen</em>, oder</li>
<li>durch Anklicken im Plan.</li>
</ul>
<p>Ist eine Haltestelle ausgewählt, setzt ein Klick auf eine freie Stelle der Zeichenfläche sie dorthin. Alternativ ziehst du sie im Plan mit der Maus. Ausgewählte Haltestellen sind blau umrandet. <strong>Esc</strong> hebt die Auswahl auf.</p>
<h2>Eigenschaften einer Haltestelle</h2>

Einstellung | Wirkung
-- | --
Name | Mehrzeiliges Feld. Mit Enter entsteht ein Zeilenumbruch, mitten im Wort wird automatisch ein Bindestrich ergänzt.
Beschriftung | Lage des Namens in acht Richtungen: N, NE, E, SE, S, SW, W, NW
Textabstand (Linien) | Schiebt den Namen um die gewählte Zahl von Linienbreiten weiter vom Symbol weg
Fett | Name fett darstellen
Linienbadges | Stehen die Badges an Endstationen wie global, unter dem Namen oder über dem Namen?
Anmerkung (Fußnote) | Die Haltestelle erhält eine hochgestellte Nummer, der Text erscheint in der Legende unter „Anmerkungen“. Nummeriert wird nach der alphabetischen Reihenfolge der Haltestellen mit Anmerkung.


<p>Wegpunkte haben nur einen Namen (für die Auswahl) und die Funktion <strong>Haltestelle löschen</strong>.</p>
<h2>Automatische Beschriftungsposition</h2>
<p><strong>Netz → Werkzeuge → Labels automatisch</strong> wählt für alle platzierten Haltestellen eine Beschriftungsrichtung. Das Programm meidet dabei die Richtungen der anschließenden Linien und Überlappungen mit anderen Namen. Der Vorgang ist ein einziger Schritt für <em>Rückgängig</em>. Danach kannst du einzelne Haltestellen von Hand korrigieren.</p>
<h2>Haltestellensymbol</h2>
<p>Das Symbol entsteht automatisch aus den Linien, die dort halten:</p>
<ul>
<li><strong>Eine Linie:</strong> Kreis</li>
<li><strong>Mehrere parallele Linien:</strong> Pille, die alle Spuren umfasst</li>
<li><strong>Linien in verschiedenen Richtungen:</strong> abgerundetes Rechteck</li>
</ul>
<p>Hält nur ein Teil der Linien, wird nur dieser Teil markiert. Kontur, Füllung und Größe stellst du im Reiter [[Entwurf]] ein.</p>
<h2>Endstationen und Badges</h2>
<p>Eine Haltestelle gilt als <strong>Endstation</strong>, wenn eine Linie dort beginnt oder endet und die Haltestelle in dieser Linie nur einmal vorkommt (keine Durchfahrt, kein Wegpunkt, keine Ringlinie). Dort wird die Textvorlage <em>Endstation</em> verwendet, und die Linienbadges der endenden Linien erscheinen neben dem Namen.</p>
<p>Zusätzlich kannst du Badges beliebiger Linien an <strong>jeder</strong> Haltestelle anzeigen: im Fenster der Haltestelle unter <em>Linienbadges an dieser Haltestelle</em> mit <strong>Linienbadge hinzufügen</strong>. Pro Badge gibt es die Option <strong>umrandet</strong> (weiß gefüllt mit Umriss in Linienfarbe). Automatisch angezeigte Badges lassen sich nicht entfernen, manuell hinzugefügte mit <strong>Entfernen</strong>.</p>
<p>Wie viele Badges pro Zeile stehen und wie sie zum Namen stehen, stellst du in den [[Plan-Einstellungen|Legende-und-Titel]] ein.</p>
<h2>Aufgesplittete Haltestellen</h2>
<p>Eine Haltestelle kann mehrere Standorte haben, etwa Bahnhof und Busbahnhof an verschiedenen Stellen.</p>
<ol>
<li>Haltestelle auswählen und <strong>Standort aufsplitten</strong> klicken. Es entsteht „Standort 2 (nicht gesetzt)“.</li>
<li>Bei dem neuen Standort auf <strong>Setzen</strong> und dann auf die Zeichenfläche klicken.</li>
<li>In der Linie zeigt die Haltestelle ein Symbol <code>#1</code>, <code>#2</code> usw. Ein Klick darauf wechselt den Standort, an dem diese Linie hält.</li>
</ol>
<p>Die Standorte werden mit einer dünnen Linie verbunden. Stärke und Farbe stellst du im Reiter <em>Entwurf</em> unter <em>Verbindung aufgesplittet</em> ein. Der Name erscheint nur einmal. <strong>Löschen</strong> entfernt einen Standort wieder.</p>
<h2>Wegpunkte</h2>
<p>Ein <strong>Wegpunkt</strong> ist eine unsichtbare Hilfsstation. Er steuert, wo eine Linie entlangläuft, ohne dass dort eine Haltestelle gezeichnet wird.</p>
<ul>
<li>Im Editor erscheint er als kleine Raute, im Export ist er nicht sichtbar.</li>
<li>Du legst ihn über <strong>Wegpunkt</strong> an und fügst ihn in der Linie wie eine Haltestelle ein (<em>Halt anhängen…</em>, in der Liste mit Präfix „Wegpunkt:“).</li>
<li>Er eignet sich, um Linien um Hindernisse zu führen oder bestimmte Verläufe zu erzwingen.</li>
</ul>
<h2>Prüfung</h2>
<p><strong>Netz → Werkzeuge → Prüfung…</strong> listet Auffälligkeiten:</p>
<ul>
<li>Haltestellen ohne Linie</li>
<li>Haltestellen in einer Linie, die noch nicht platziert sind</li>
<li>nicht gesetzte Standorte</li>
<li>mehrere Haltestellen an derselben Rasterposition</li>
<li>Linien mit weniger als zwei platzierten Halten</li>
<li>sich überlappende Beschriftungen und Beschriftungen, die auf einer anderen Haltestelle liegen (geschätzt)</li>
</ul>
<p>Ein Klick auf eine Meldung wählt die betroffene Haltestelle aus und schließt das Fenster.</p></body></html><!--EndFragment-->
</body>
</html>