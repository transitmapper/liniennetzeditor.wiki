## Was wurde mit KI gemacht?

Der Liniennetz-Editor wurde mit Unterstützung von künstlicher Intelligenz entwickelt. Verwendet wurde dafür **Claude von Anthropic**. Die KI hat dabei geholfen,

- das Konzept und die Berechnungslogik zu entwerfen (Routing im 0°/45°/90°-Raster, Rundungen, Bündelung paralleler Linien),
- den Programmcode zu schreiben und zu überarbeiten,
- Begleittexte wie die `SECURITY.md` und dieses Wiki zu verfassen.

Der Autor hat die Ergebnisse geprüft und das Programm getestet. Auch die Entscheidungen, was der Editor können soll und wie er sich bedienen lässt, stammen vom Autor.

## Enthält das Programm selbst KI?

**Nein.** Der Editor enthält keine KI-Funktionen. Die Pläne entstehen ausschließlich durch feste, nachvollziehbare Berechnungen im Browser. Auch die Funktion *Labels automatisch* arbeitet mit einer einfachen Regel und nicht mit KI.

## Was passiert mit meinen Daten?

Der Editor läuft vollständig in deinem Browser. Deine Pläne, Projektdateien, Bilder und Entwürfe werden nicht an einen Server und nicht an einen KI-Dienst gesendet. Details stehen in der Datenschutzerklärung, die du im Editor unten über den Link *Datenschutz* erreichst.

## Verlässlichkeit

Obwohl der Code geprüft und getestet wurde, kann er Fehler enthalten, wie jede Software. Das Programm wird ohne Gewähr bereitgestellt (siehe MIT-Lizenz im Repository). Für die Praxis heißt das:

- Speichere dein Projekt regelmäßig als `.json`-Datei, siehe [[Erste Schritte|Erste-Schritte]].
- Kontrolliere exportierte Pläne vor der Veröffentlichung auf Vollständigkeit und Richtigkeit, vor allem bei Haltestellennamen, Linienverläufen und Bedienungsangaben.
- Fehler und Wünsche bitte als Issue im [[Repository](https://github.com/transitmapper/liniennetzeditor/issues/new/choose)](https://github.com/transitmapper/liniennetzeditor/issues/new/choose) melden. Falls du in dieser Dokumentation etwas findest, das nicht zur aktuellen Version passt, gilt dasselbe.

## Dokumentation

Dieses Wiki wurde ebenfalls mit Unterstützung von KI erstellt. Grundlage war der Quellcode des Editors in der Version 1.1. Bei Abweichungen zwischen Wiki und Programm gilt das Verhalten des Programms.