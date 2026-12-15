# Gasdruckfeder-Rechner & 2D-CAD-Editor

2D-CAD-Editor und Rechner für Gasdruckfedern an Klappen, Türen und Toren. Du zeichnest die Klappe, legst den Schwenkbereich und die gewünschten Handkräfte fest, und das Tool zeigt, wo die Feder montiert werden soll und welche du kaufen kannst.

**Live ausprobieren:** https://mariofritzer.github.io/gasdruckfeder-rechner/

Eine einzige HTML-Datei, kein Server und keine Installation. Läuft im Browser am Computer und am Handy.

## Was das Tool kann

- **Klappe zeichnen:** Rechteck, Hohlprofil, Kreis, Dreieck und frei gezeichnetes Polygon. Teile lassen sich ziehen, skalieren, drehen, duplizieren und ausblenden.
- **Gewicht und Schwerpunkt automatisch:** aus Form, Tiefe und Werkstoff. Es gibt eine Werkstoffliste (Stahl, Alu, Holz, Kunststoffe, Dämmstoffe, Torblatt-Sandwich) und einen eigenen 3-Schicht-Verbund.
- **Drehpunkt O frei verschiebbar:** mit der Maus ziehen oder Koordinaten eingeben.
- **Rollen der Teile:**
  - *Klappe:* bewegt sich mit und zählt zum Gewicht.
  - *Fixteil:* Rahmen, Wand, Zarge.
  - *No-Mount:* Sperrzone, in der weder Anlenkpunkt noch Feder liegen dürfen. Sie kann auch mit der Klappe mitwandern (z. B. ein Schloss).
- **Kraftverlauf:** Handkraft am Griff über den ganzen Schwenkbereich, mit Übertotpunkt, Endlagenkräften und Animation.
- **Temperatur:** Die Federkraft wird mit der absoluten Temperatur umgerechnet. Das Diagramm zeigt zusätzlich den kältesten und heißesten Tag.
- **Kollisionsprüfung:** Feder und Klappe gegen Fixteile und Sperrzonen, einstellbar pro Bauteil. Der Bereich um das Scharnier wird ignoriert.
- **Optimierer und Heatmap:** findet Punkt A, Punkt B und die Kraft F1. Du wählst, was fix bleibt. Punkt A oder B darf auch in der Luft liegen, wenn noch nichts gebaut ist. Die Heatmap zeigt gute und blockierte Montagebereiche.
- **Was soll ich kaufen?** Schlägt gängige Größen (Länge, Hub, Kraft) vor, schreibt eine fertige Kaufzeile und gibt an, wohin A oder B müssen. Mit **Angebot prüfen** fügst du den Text eines Händlers ein, zum Beispiel `Gasdruckfeder 300 mm 400 N Schwarz, 190 mm komprimiert, 110 mm Hub`, und das Tool sagt, ob die Feder passt.
- **Lastfälle und Sicherheit:** Wind (km/h, Richtung), Zusatzlast auf der Klappe (z. B. Schnee) und Federalterung (% Kraftverlust). Der Lastfall erscheint als weiße Strich-Punkt-Kurve im Diagramm, und es gibt eine Warnung, wenn die Klappe in einer Endlage nicht mehr hält.
- **Endlagen-Dämpfung:** Schätzt die Aufprallgeschwindigkeit an der Klappenspitze (obere Grenze, ohne Reibung) und bewertet sie von sanft bis sehr hart.
- **Montage-Maßblatt:** Übersicht plus Detailansicht, Tabelle aller Bohr- und Montagepunkte relativ zu O (mit Abstand zu den Bauteilkanten), Federlängen und Kaufzeile. Als PNG speichern oder drucken.
- **Mehrere Projekte:** Beliebig viele Projekte im Browser, umbenennen, duplizieren, löschen.
- **Maße direkt tippen:** Bei markiertem Teil oder beim Polygonzeichnen einfach tippen: `800x40`, `@100,-50`, `r45`, beim Polygon `250<45` oder `100,50`.
- **Deutsch / Englisch:** Umschaltbar im Kopf, wird gemerkt. Maßblatt und Kopiertexte folgen der Sprache.
- **Datenblatt:** Zusammenfassung zum Kopieren.
- **Bedienung:** Rückgängig und Vorwärts (Strg+Z / Strg+Y), Speichern und Laden als JSON, automatisches Speichern im Browser, Zwei-Finger-Zoom und eigenes Layout fürs Handy. Die Berechnung läuft im Hintergrund, damit nichts ruckelt.

## So gehst du vor

1. Unter **Teile** die Klappe nachbauen: Form, Maße, Werkstoff und Tiefe. Rahmen als *Fixteil* und Sperrzonen als *No-Mount* anlegen.
2. Unter **Feder** den Schwenkbereich, den Drehpunkt O und die Endlagenkräfte (kg) eintragen, die du am Griff haben willst.
3. Den Suchmodus wählen (A fix, B fix oder beide frei) und den Optimierer starten.
4. Unter **Ergebnis** den Kraftverlauf prüfen und bei **Was soll ich kaufen?** eine Feder suchen.
5. Punkte A und B an die Stelle setzen, wo die Federaugen wirklich sitzen, und das Ergebnis nochmal prüfen.

## Die Oberfläche erklärt

### Übersicht

![Übersicht](docs/01-uebersicht.png)

1. **Bauteileliste** – alles, was du zeichnest: Rahmen (*Fix*), Klappe, Verstärkungen und Sperrzonen. Auge = ein-/ausblenden, ✕ = löschen. Die Masse jedes Teils wird aus Fläche, Tiefe und Material berechnet.
2. **Eigenschaften** des gewählten Teils: Rolle (Klappe / Fixteil / No-Mount), Größe, Position, Drehung, Material. Bei Sperrzonen legst du hier fest, wofür sie gilt (Punkt A, Punkt B, Feder) und welchen Sicherheitsabstand sie hat.
3. **O** – der Drehpunkt der Klappe. Per Maus/Finger verschiebbar oder über die Felder X/Y eingeben.
4. **A** – Anlenkpunkt der Feder am Rahmen (fest). Kann frei in der Luft liegen, wenn du noch nichts gebaut hast.
5. **B** – Anlenkpunkt der Feder an der Klappe. Bewegt sich beim Schwenken mit.
6. **H** – Griff, an dem du die Klappe bedienst. Hier wird die Handkraft in kg angezeigt (z. B. −3,0 kg = Klappe drückt nach „zu“).
7. **S** – Schwerpunkt der Klappe, aus allen Klappenteilen berechnet.
8. **Sperrzone (No-Mount)** – hier darf weder A noch B noch die Feder hin (rot schraffiert).
9. **Werkzeugleiste** – Raster-Snap, Heatmap, Zoom, Zentrieren.
10. **Animation** – Play oder Schieberegler: die Klappe schwenkt durch den Bereich, Kollisionen werden markiert.
11. **Gasdruckfeder & Schwenkbereich** – Anzahl Federn, Ausschubkraft F1 (bei 20 °C), Progression, Winkelbereich, Drehpunkt, Temperatur (heute, kältester, heißester Tag) und – falls schon gekauft – Hub, Länge und Reibung.
12. **Endlagen-Andruckkräfte** – wie fest soll die Klappe unten und oben angedrückt werden? Dazu die Optionen für Punkt A/B in der Luft, Kollisionsprüfung und der Suchmodus für den Optimierer.

### Heatmap: wo soll Punkt A hin?

![Heatmap](docs/02-heatmap.png)

1. **Heatmap-Knopf** – berechnet im Hintergrund für viele Positionen von A, wie gut sie passen.
2. **Legende** – grün = sehr gut, gelb = Kompromiss, rot = blockiert oder unmöglich (Sperrzone, Kollision, Feder passt nicht).
3. **Klick auf ein Feld** setzt A genau dorthin.

### Live-Auswertung und Kraftverlauf

![Auswertung](docs/03-kraftverlauf.png)

1. **Klappenmasse** und Lage des Schwerpunkts S.
2. **Aktuelle Kraft am Griff** beim eingestellten Winkel (Minus = drückt zu, Plus = drückt auf).
3. **Federlänge min/max** und Hub über den ganzen Schwenkbereich, dazu die Kraft in der kurzen Stellung (F2).
4. **Übertotpunkt** – ab diesem Winkel kippt die Klappe von selbst von „zu“ auf „auf“.
5. **Kurve der Handkraft** über den Winkel: grün = Klappe wird aufgedrückt, orange = zugedrückt. Die gestrichelten Linien zeigen kalten und warmen Tag.
6. **Legende** – violette Punkte sind deine Soll-Endlagen, rote Abschnitte Kollisionen.

### Was soll ich kaufen?

![Kaufen](docs/04-kaufen.png)

1. **Passende Feder finden** – sucht aus gängigen Katalogtypen die Federn, die zu Geometrie und Wunschkräften passen.
2. **Angebot prüfen** – füge einen Amazon-Text ein (z. B. „Gasdruckfeder 300 mm 400 N, 110 mm Hub“) und das Tool sagt, ob die Feder bei deinen Punkten funktioniert.
3. **Vorschlag** mit Stückzahl, Länge und Kraft. Das Etikett zeigt, ob die Wunschkräfte getroffen werden.
4. **Kauftext** – genau so, wie er im Shop stehen sollte (Länge, Kraft in N und kg, Hub, eingefahrene Länge, Halterung, Stückzahl).
5. **Übernehmen** setzt Feder und, falls nötig, einen versetzten Punkt A direkt im Editor.

### Am Handy

![Handy](docs/05-handy.png)

1. **Rückgängig / Wiederholen**, Speichern, Laden und Beispiel oben in der Kopfzeile.
2. **Zeichenfläche** – ein Finger verschiebt Punkte, zwei Finger zoomen und verschieben die Ansicht.
3. **Animationsleiste** mit Play und Winkel-Schieberegler.
4. **Reiter** *Teile / Feder / Ergebnis* wechseln die Bedienfelder unter der Zeichenfläche.

## Annahmen und Grenzen

- Berechnung in 2D: Alles liegt in einer Schnittebene, Gewichte werden über die Tiefe gerechnet.
- Die Handkraft wirkt senkrecht zum Hebel zwischen Drehpunkt O und Griff H.
- F1 gilt bei 20 °C und voll ausgefahrener Feder. Die Kraft steigt beim Einfahren mit dem Progressionsfaktor (k-Faktor).
- **Reibung** wird nur als angenommener Wert im Datenblatt ausgewiesen und ändert die Kurve nicht. Echte Werte gibt der Hersteller an.
- Nicht eingerechnet: Gewicht der Federn und Beschläge, Dichtungen (Wind, Zusatzlast und Alterung nur im Lastfall, nicht im Optimierer) sowie Teile in Sperrzonen, auch wenn sie mitfahren.
- Die Werkstoffdichten sind Richtwerte. Bei Herstellerteilen die Dichte selbst eintragen.
- Die Größenliste der Kaufvorschläge entspricht üblichen Online-Angeboten. Ob jede Kombination lieferbar ist, wird nicht geprüft.
- `N / 10` ergibt die Angabe in kg, wie bei Händlern üblich. Die Berechnung selbst nutzt 9,81 m/s².

**Vor dem Kauf prüfen:** Hub und Länge laut Angebot, wie die Länge gemessen wird (Mitte bis Mitte der Befestigung), und wo die Halterungen die Punkte A und B verschieben.

## Hinweis

Das Tool ist eine Hilfe für Bastler und Planer, keine Statikberechnung. Bei Klappen, die Personen verletzen können (große Tore, Deckenklappen), die Auslegung vom Hersteller prüfen lassen und eine Sicherung vorsehen.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
