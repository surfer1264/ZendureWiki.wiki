# die Winterfrage
"Was mache ich mit meinen Akkus im Winter?" ist die immer wiederkehrende wichtige Frage jedes Jahr.

Die Antwort ist nicht einfach und so vielfältig wie die Welt. Kein PV-System da draußen ist gleich und daher sind die Empfehlungen auch sehr unterschiedlich.

## Einflussfaktoren
Was beeinflusst eine Antwort? 

- Werden die Akkus drinnen frostfrei gelagert? oder überwintern die Akkus draußen?
- Werden die Akkus von einer übergeordneten großen PV Anlage regelmäßig versorgt? oder sind die Akkus Teil eines kleinen/einfachen BKWs.
- Gibt es AC-Lademöglichkeit (Hyper, SF800.....) oder nicht (SF1200/2000)?
- Ist genug PV Leistung vorhanden, um die Akkus im Winter voll zu bekommen oder nicht? 
- Kann ich meine Akkus mit anderen Mitteln (ioBroker, HomeAssistent etc.) überwachen oder muss ich mich auf die Zendure App und den SoC Level verlassen?

**Wichtig:** Der State of Charge (SoC, Ladezustand) der Akkus ist keine zuverlässige Größe. 25% können auch nur 5% sein, nach mehreren Tagen Dunkelflaute. Gerade die Akkus an Systemen ohne AC-Lademöglichkeit sind absturzgefährdet (Tiefentladung).

## Maßnahmen:

### Entladegrenze
die Entladegrenze hochsetzen (z.B.: auf 50%), Sie schafft 
- die Reserve nach unten (weit weg von Tiefentladung)
- erhöht die Chance an "guten" Tagen die 100 zu erreichen (Kalibrierung)

Beispiel: Dezember 2024 war grauenhaft. Meine beiden 370Wp-Panels haben im Tagesdurchschnitt 300Wh geliefert. Die Akkus waren 2-mal bei 100%. 

### Abbauen
der PV-Ertrag zw. guten und schlechten Monaten kann den Faktor 10 erreichen. Die großen Akkupacks voll zu bekommen ist unwahrscheinlich. Wenn auch das Hochsetzen der Entladegrenze keine vollen Akkus bringt, dann kann das Einlagern eine gute Idee sein.

**Wichtig:** erst Akkus auf 100%, leicht Entladen auf 80%, erst dann Einlagern. In diesem Modus sollten sie drei Monate gut verweilen können. Der Februar kann manchmal schon ein Top-Monat sein (in 2025 war er es) für einen erneuten Anschluss.

### AC-Laden
Mit AC-Laden kann man das Laden auf 100% sicher regelmäßig erzwingen

### Thermobox
Wer seine Akkus draußen angeschlossen lässt (ich tue das), kann die Akkus in eine Thermobox verlagern (manche nehmen einen alten Kühlschrank). Bis zu 15 Grad Unterschied kann das ausmachen und die Akkus rutschen eher selten in den Negativ-Bereich

**Wichtig:** Die Akkus ohne "S" oder "X" im Zusatz sollten reingeholt ("Abbauen" ) werden. Die AB1000 haben keine Heizfunktion und verweigern das Laden bei negativen Temperaturen (im Akku).
















