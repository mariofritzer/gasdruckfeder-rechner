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
- **Datenblatt:** Zusammenfassung zum Kopieren.
- **Bedienung:** Rückgängig und Vorwärts (Strg+Z / Strg+Y), Speichern und Laden als JSON, automatisches Speichern im Browser, Zwei-Finger-Zoom und eigenes Layout fürs Handy. Die Berechnung läuft im Hintergrund, damit nichts ruckelt.

## So gehst du vor

1. Unter **Teile** die Klappe nachbauen: Form, Maße, Werkstoff und Tiefe. Rahmen als *Fixteil* und Sperrzonen als *No-Mount* anlegen.
2. Unter **Feder** den Schwenkbereich, den Drehpunkt O und die Endlagenkräfte (kg) eintragen, die du am Griff haben willst.
3. Den Suchmodus wählen (A fix, B fix oder beide frei) und den Optimierer starten.
4. Unter **Ergebnis** den Kraftverlauf prüfen und bei **Was soll ich kaufen?** eine Feder suchen.
5. Punkte A und B an die Stelle setzen, wo die Federaugen wirklich sitzen, und das Ergebnis nochmal prüfen.

## Annahmen und Grenzen

- Berechnung in 2D: Alles liegt in einer Schnittebene, Gewichte werden über die Tiefe gerechnet.
- Die Handkraft wirkt senkrecht zum Hebel zwischen Drehpunkt O und Griff H.
- F1 gilt bei 20 °C und voll ausgefahrener Feder. Die Kraft steigt beim Einfahren mit dem Progressionsfaktor (k-Faktor).
- **Reibung** wird nur als angenommener Wert im Datenblatt ausgewiesen und ändert die Kurve nicht. Echte Werte gibt der Hersteller an.
- Nicht eingerechnet: Gewicht der Federn und Beschläge, Wind, Schnee, Dichtungen sowie Teile in Sperrzonen, auch wenn sie mitfahren.
- Die Werkstoffdichten sind Richtwerte. Bei Herstellerteilen die Dichte selbst eintragen.
- Die Größenliste der Kaufvorschläge entspricht üblichen Online-Angeboten. Ob jede Kombination lieferbar ist, wird nicht geprüft.
- `N / 10` ergibt die Angabe in kg, wie bei Händlern üblich. Die Berechnung selbst nutzt 9,81 m/s².

**Vor dem Kauf prüfen:** Hub und Länge laut Angebot, wie die Länge gemessen wird (Mitte bis Mitte der Befestigung), und wo die Halterungen die Punkte A und B verschieben.

## Hinweis

Das Tool ist eine Hilfe für Bastler und Planer, keine Statikberechnung. Bei Klappen, die Personen verletzen können (große Tore, Deckenklappen), die Auslegung vom Hersteller prüfen lassen und eine Sicherung vorsehen.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
