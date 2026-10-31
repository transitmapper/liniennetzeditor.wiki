## Hintergrund
 
Der Editor entstand als Hobbyprojekt: Liniennetzpläne für Stadtnetze und regionale Verkehrsnetze wurden bisher mit Microsoft Publisher erstellt. Da Publisher Ende Oktober 2026 eingestellt wird und kein passender Ersatz gefunden wurde, entstand dieser Editor.
 
## Grundidee
 
Der Arbeitsablauf klassischer Grafikprogramme wird umgedreht:
 
- Du **beschreibst** das Netz: Linien, Kategorien, Haltestellen und ihre Zuordnung.
- Du **platzierst** nur die Haltestellen auf einem Raster.
- Das Programm **berechnet** Verbindungen, Rundungen, Bündelung, Symbole und Legende.
Das Ergebnis ist ein Plan im modernen Look mit Linien nur in 0°, 45° und 90° und runden Knicken.
 
## Technik
 
- Web-Anwendung, rein im Browser, ohne Backend
- Oberfläche mit **React** und **Fluent UI 9** (Aussehen ähnlich Office), Zustandsverwaltung mit **Zustand**, Build mit **Vite**
- Berechnung und Zeichnung in einem eigenen Modul (`src/core/engine.js`); die Darstellung ist **SVG**, deshalb verlustfrei skalierbar und für den Druck geeignet
- Projekte und Entwürfe als JSON
- Veröffentlichung als statische Webseite über GitHub Pages (automatisch per GitHub Action bei jedem Push auf `main`)
- Ein Windows-Programm ließe sich später mit Tauri oder Electron aus derselben Web-App erzeugen.
## Datenmodell (Kurzfassung)
 
- **Entwurf:** Kategorien, Haltestellensymbol, Textvorlagen, Zeichenstile und Legendentexte, wiederverwendbar
- **Linienkategorie:** Stärke und Strichart (z. B. „häufig“, „selten bedient“)
- **Linie:** Name, Farbe, Iconform, Abschnitte aus Haltestellen (Stamm und Äste), optional Ring
- **Haltestelle:** Name, Rasterposition, Beschriftungsposition, optional mehrere Standorte
- **Verbindung:** wird pro Kante aus den Linien abgeleitet, damit Linien auf demselben Abschnitt deckungsgleich verlaufen und gebündelt werden können
## Stand der Umsetzung
 
**Umgesetzt**
- Stamm, Äste, Ringlinien, „folgt Linie“, Durchfahrt, zeitweise Bedienung, Richtungshalt, Kopplung
- Routing in 0°/45°/90° mit Rundungen und Bündelung paralleler Linien mit einstellbarer Reihenfolge
- aufgesplittete Haltestellen, Wegpunkte, Fußnoten, Linienbadges (auch auf Verbindungen)
- Kategorien, Textvorlagen, Zeichenstile, Legende und Linienübersicht
- Zeichenobjekte (Flüsse, Grenzen, Flächen), freie Texte, Astanmerkungen, Bilder
- Hintergrundbild als Pausvorlage, Auswahlmodus mit Export und Import von Teilnetzen
- Rückgängig/Wiederholen, Prüffunktion, automatische Beschriftungspositionen
- CSV-Import und -Export
- Export als SVG, PNG, PDF
**Ideen für die Zukunft**
- Zwischenpunkte pro Verbindung für noch mehr Kontrolle über den Verlauf
- Zeichenobjekte (z. B. eine Landeskarte) als wiederverwendbare Datei für mehrere Pläne
- unterschiedliche Bedienung auf demselben Abschnitt (z. B. nur samstags)
- PDF-Export mit eingebetteten Schriften
- Berechnung im Web Worker und Zwischenspeicherung für sehr große Netze
- Windows-Paket mit Tauri
- weitere Sprachen für die Oberfläche
## Risiken und Gegenmaßnahmen
 
- Bündelung und Spurwechsel an Knoten mit vielen Linien sind algorithmisch anspruchsvoll. Gegenmaßnahme: manuelle Eingriffe pro Verbindung.
- Automatisches Routing liefert nicht immer das schönste Ergebnis. Gegenmaßnahme: umschaltbare Varianten, Haltestellenposition als zentrale Stellschraube.
- In dichten Regionen sind Beschriftungsüberlappungen kaum zu vermeiden. Gegenmaßnahme: manuelle Beschriftungsposition und Prüfung.