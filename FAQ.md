## Allgemein
 
**Muss ich etwas installieren?**
Nein. Der Editor ist eine Webseite und läuft in jedem aktuellen Browser.
 
**Werden meine Daten irgendwohin gesendet?**
Nein. Es gibt keinen Server und kein Konto. Projekte liegen nur auf deinem Rechner. Im Browser werden lediglich die Liste „Zuletzt verwendet“ (die letzten vier Projekte) im lokalen Speicher (`localStorage`) abgelegt. Du kannst sie über die Browsereinstellungen jederzeit löschen.
 
**Gibt es den Editor auch auf Englisch?**
Derzeit nur auf Deutsch. Die Überschriften der Legende lassen sich zusätzlich auf Englisch anzeigen.
 
## Speichern
 
**Mein Projekt ist weg, als ich den Tab geschlossen habe.**
Der Editor speichert nicht automatisch und warnt beim Schließen des Tabs nicht. Speichere regelmäßig mit `Strg+S`. Die Liste „Zuletzt verwendet“ im Startbildschirm hält die vier zuletzt gespeicherten oder geöffneten Stände vor. Bei sehr großen Projekten (z. B. mit vielen Bildern) kann der Browserspeicher dafür zu klein sein, dann werden weniger Einträge behalten.
 
**Wohin wird die Datei gespeichert?**
In den Download-Ordner deines Browsers, wie bei jedem Download. Der Dateiname entspricht dem Titel des Plans.
 
**Die Projektdatei ist sehr groß.**
Eingefügte Bilder (*Bild einfügen…*) werden in der Datei gespeichert. Verwende kleinere Bilder oder nutze das Hintergrundbild zum Abpausen, das nicht gespeichert wird.
 
**Kann ich den Plan in anderen Programmen weiterverwenden?**
Als SVG ja, z. B. in Inkscape oder Affinity. Siehe [[Export]].
 
## Bedienung
 
**Ich kann eine Haltestelle nicht aus der Liste auf den Plan ziehen.**
Das Ziehen aus der Liste gibt es nicht. Wähle die Haltestelle aus und klicke auf die gewünschte Stelle im Plan, siehe [[Haltestellen und Wegpunkte|Haltestellen-und-Wegpunkte]].
 
**Ein Klick auf eine Verbindung öffnet kein Fenster.**
Ist eine Haltestelle ausgewählt und die Verbindung gerade mit nur einer Linie, setzt der Klick die Haltestelle. Drücke `Esc` und klicke noch einmal.
 
## Darstellung
 
**Eine Linie fehlt im Plan.**
Prüfe, ob sie im Linienfenster als „im Editor sichtbar“ markiert ist, ob mindestens zwei Halte platziert sind und ob die *Prüfung* eine Meldung zeigt. Im Export sind ausgeblendete Linien immer zu sehen.
 
**Eine Haltestelle wird nicht gezeichnet.**
Wegpunkte erscheinen nur im Editor. Eine Haltestelle, die in allen Linien nur als Durchfahrt vorkommt, bekommt kein Symbol. Außerdem muss sie platziert sein.
 
**Die Verbindung sieht unschön aus.**
Verschiebe zuerst die Haltestelle um ein Kästchen. Dann probiere das Verbindungsfenster (Verlauf schräg/rechtwinklig, Knick umlegen). Mehr in [[Verbindungen]].
 
**Die Reihenfolge der Linien im Bündel ist falsch.**
Klicke auf die Verbindung und ändere sie im Fenster. **Automatisch** stellt die Standardreihenfolge wieder her.
 
**Beschriftungen überlappen sich.**
Nutze *Labels automatisch* oder wähle für die betroffenen Haltestellen eine andere Beschriftungsposition (N, NE, E …). Auch ein Textabstand oder ein Zeilenumbruch im Namen helfen. Die *Prüfung* zeigt mögliche Überlappungen.
 
## Export
 
**Das PDF öffnet sich nicht.**
Der PDF-Export nutzt ein neues Fenster und den Druckdialog. Erlaube Pop-ups für die Seite.
 
**Die Schrift sieht in der exportierten Datei anders aus.**
Schriften werden nicht eingebettet. Siehe [[Export]].
 
## Bekannte Einschränkungen
 
- Die automatische Beschriftungsplatzierung ist eine einfache Heuristik; in dichten Regionen sind manuelle Korrekturen nötig.
- PDF nur über den Druckdialog des Browsers, ohne eigene Schriften-Einbettung in SVG.
- Bei jeder Änderung wird das gesamte Netz neu berechnet; bei sehr großen Netzen kann die Bedienung langsamer werden.
- Keine Mehrbenutzerbearbeitung, keine Cloud-Synchronisation.
- Das Hintergrundbild (Pausvorlage) wird nicht gespeichert.
Fehler gefunden oder einen Wunsch? Bitte ein **Issue** im [Repository auf GitHub](https://github.com/transitmapper/liniennetzeditor/issues/new/choose) anlegen und, wenn möglich, eine Projektdatei anhängen (ohne vertrauliche Inhalte).
 