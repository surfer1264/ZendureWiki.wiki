Die unendliche Gechichte des StateOfCharge und dessen Interpretation

* "Warum springt der SoC von 80 auf 100?"
* "Warum hält mein Hub die Entladegrenze von 10 nicht ein?"
* "Die Effizienz stimmt nicht.. eigentlich hätte der Akku 1kwh laden müssen von 50 auf 100, hat aber nur 700Wh geladen?"

usw. usf.

Die Antwort ist immer die Gleiche...Der SoC wird in den Akkus nicht zuverlässig ermittelt.

Ursache:
* Der Spannungslevel als Messinstrument taugt bei LiefPO4 nicht (die Kurve ist einfach zu flach)
* Man könnte die Lade- und Entladeströme messen und daraus den SoC Level bestimmen, und genau das klappt bei den Akkus genau nicht (gut)

Ich hoffe Ihr könnt die Kurven erkennen
* Oben: eine meiner Zellspannungen
* Mitte: Ladeleistung in die Akkus
* Unten: StateOfCharge (15% meine Entladegrenze im September) ; Hub ist im Standby

Die senkrechte (grüne) Linie startet bei 06:40.

Sonnenaufgang in Berlin 6:40.

* Der Hub meldet KEINE Ladeleistung (waagerechter roter Strich, Mitte)

ABER
* Oh Wunder: Zellspannung schon um 40mV angestiegen (von 3,21V auf 3,25V) (ohne Ladeleistung? hmmm).
* Der PV Eingang ist übrigens zeitgleich auch NULL laut Hub (hier nicht dargestellt).


Das zeigt nochmal eindrücklich, **kleine Lade- und Entladeleistungen** werden nicht erfasst....und deshalb ist und bleibt der SoC einfach ungenau.

- Wichtig: Der hier gezeigt Effekt ist unkritisch. Den gegenteiligen  Effekt gibt es aber auch. Der Ladezustand nimmt ab ohne das sich der SoC verändert. Betroffen sind hier insbesondere die AC-fähigen Hub-Systeme. Ein Grund: die Hubs schalten bei Erreichen der unteren Entladegrenze der Akkus nicht ab, sondern versorgen sich weiter über den Akku. Diese geringen Entladeströme werde nicht registriert. Der SoC reflektiert das (leider) nicht.


Fazit: Mit dem SoC irgendwas ausrechnen zu wollen ...verbietet sich.

<img width="1434" alt="image" src="https://github.com/user-attachments/assets/e258eb2c-3b98-441e-937a-82dc2aa817a0" />


Folgendes Beispiel zeigt das auch eindrucksvoll:

- Zwei Akkus
- wenig Ladeleistung im Oktober
- Entladegrenze bei 20%
- Akkus immer leer am Abend (mit Abschalten)
- Aufzeichnung von minimalen Zellspannungen jeden Morgen (1h nach Sonnenaufgang)
- identische Lichtsituation ("Einheitsgrau") jeden Morgen

und trotzdem wandert die Zellspannung in kleinen Schritten nach oben. Definitiv wird der Akku geladen. Dies drückt sich nicht in der Bewertung des SoC aus.

<img width="828" height="452" alt="image" src="https://github.com/user-attachments/assets/c880d254-8785-4754-810d-ebd8d916cd32" />


