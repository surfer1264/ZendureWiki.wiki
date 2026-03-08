# Eine typische Ladekurve

Im Bild zu sehen (24h Raster)
- oben Zellspannung
- Mitte SoC
- unten Ladeleistung und Status


![Screenshot 2025-11-30 163709](https://github.com/user-attachments/assets/fab5fe45-954d-4cd5-86b3-37dfa80abc11)


Das obige Bild zeigt die typischen Phasen eines LifePO4 Akkus
- das Laden startet gegen 07:30 und die Zellspannungen erreicht sehr schnell die 3,3V (SoC erst bei 20%)
- ab 3,4V geht's schnell in Richtung 100%, wenn die Ladeleistung hoch bleibt
- zw. 07:30 und 08:30 steigt die Zellspannung, aber Ladeleistung gleich NULL (das typische Verhalten von Zendure) 
- bei ca. 3,55V sind die 100% erreicht
- da Bypass hier "Automatisch ein", wird der Akku "abgeklemmt" von der Ladespannung und beruhigt sich in Richtung 3,3V (ohne jegliche Lade-/Entladeleistung)
- Wenn der Akku entladen wird, bewegt sich die Spannungskurve im Bereich von 3,3V bis 3,1V in Abhängigkeit von der Entladeleistung ziemliche linear nach unten und stoppt bei der unteren Entladegrenze (hier 13%). Die Spannung erholt sich nach dem Standby auf 3,15V. 


Die Kalibrierung erfolgt bei der maximalen Ladespannung. Diese liegt bei ca. 3,55V bis 3,6V einer Zelle. 

## Bewertung der Zellspannungen

Bewertung

- Zellspannung 3,50...3,60 V => 100%, Kalibrierung
- Zellspannung 3,35...3,50 V => NICHT VOLL, LADEN, LADEN, LADEN
- Zellspannung 3,10...3,35 V => Betriebsbereich Laden/Entladen
- Zellspannung 2,70...3,10 V => ENTLADEN; kurz vor Leer bis GANZ Leer, (unter 3V vermeiden)
- Zellspannungen darunter => Wollen wir auf keinen Fall haben


# Laden auf 100%
Das Laden auf 100% kalibriert den Akku. Das ist wie ein Reset.
Das Laden auf 100% bringt einfach Sicherheit. Im Winter kann das lange dauern. Maßnahmen zum Beschleunigen sind dann: 

* Hauseinspeisung stoppen.
* Jegliche Energiemodi deaktivieren. 
* Die Entladegrenze sollte auf 50% gehen.
* Manche nutzen ein externes Ladegerät (gibt es bei Zendure)
* Hyper Nutzer können AC Laden einsetzen.

**Übrigens** das Laden auf 100% kann auch mal (gefühlt) lange dauern. Da der SoC nicht korrekt berechnet wird (ich wiederhole mich hier), kann die Anzeige schon mal bei 99% stehen (obwohl sie real nicht bei 99% ist) und dann lädt der Akku und lädt und lädt. **_Akku voll_** wird durch die erreichte Ladespannung von knapp unter 3,6 V bestimmt. Der passiver Balancer orchestriert den Zellabgleich.
Ein SoC von 99% und einer Zellspannung _volMax_ von 3,4V ist eben nicht (fast) voll. Das sieht man allerdings nur, wenn man die Zellspannung auch kennt. 3,4V sind vielleicht erst 90% und das begründet dann auch das lange Warten auf 100%.

**Übrigens** Um so mehr Akkus, um so länger kann der Sprung von 99% auf 100% dauern, beobachten User. Auch hier: WARTEN
Schaut Euch hier die Details an: [Laden auf 100% im Detail](https://github.com/surfer1264/ZendureWiki/wiki/Laden-auf-100%25-‐-Details)

**Übrigens** das passiert auch:

User schreiben: "Mein AB2000 meldet einen SoC von 50%, müsste also ca. 1,0kwh laden, lädt aber schon 1,5kwH und ist immer noch nicht voll. Was soll ich tun?" Meine Antwort: Warten!

Den gegenteiligen Effekt gibt es auch: Der Akku meldete 50% und schaltete nach 0,5kwH Ladung in den Bypass.

# Alternative: Laden mit wenig Stress

Was wäre, wenn man die Ladegrenze auf 90% stellt?

Die optimale Betriebsspannung liegt im Bereich 3,1V bis 3,3V. Unterhalb 3V oder an der Ladeobergrenze von 3,6V haben die Zellen **Stress**.

Ich habe die Ladeobergrenze auf 90% gesetzt und den Bypass auf IMMER AUS gesetzt.
Das Ergebnis sieht man am folgenden Bild. Gegen 14:30 ist der SOC-Level 90% erreicht.
Die Ladespannung steigt bis dahin kaum über die 3,4V und fällt nach Erreichen der Ladegrenze sofort auf ein normales Niveau zurück. 
Der Akku bleibt weiter aktiv. Der Energiemodus (in meinem Fall der intelligente Abgleich) verrichtet weiter seine Arbeit. Die Leistung der Solarpanele wird ggf. gedrosselt. Der Akku wird punktuell geladen/entladen ohne das die Zellspannungen zappeln.

**Wirkung:** 

* Man verzichtet auf die letzten 10% Kapazität, wenn man sich das leisten will und kann.
* Inwiefern die 90% tatsächlich auch 90% sind, lässt sich hier schlecht beantworten, denn der Fakt, dass das BMS den SoC nicht exakt ermitteln kann bleibt ja erhalten.
* Auf alle Fälle **stressarm** für den Akku mit wahrscheinlich positiver Langzeitwirkung. Die stressigen 3,6V werden hier nicht angesteuert.
* Zelldrift lässt sich in dem kurzen Test (1,5h) nicht feststellen.

Trotzdem wäre auch hier die Empfehlung immer mal wieder auf die 100% zu gehen.

Leider ist dieser Weg mit einigen manuellen Aufwänden verbunden, das Runter- und Hochsetzen der Ladegrenze und das bewusste Ansteuern der 100% muss man eben im Blick behalten. Das ist alles kein Selbstläufer in diesem Modus, aber machbar.


![Laden bis 90](https://github.com/surfer1264/ZendureWiki/blob/main/Bild6_HA.jpeg)



# Automatisches Kalibrieren
In Zusammenarbeit mit einem SF1200 oder SF2000 gibt es keine automatische Prozedur zur Kalibrierung des Akkus. Die Hubs stoßen das nicht an und der Akku von allein schon mal gleich gar nicht.

Der Grund ist ganz einfach. Das schnelle Laden auf 100% kann im Winter nicht sichergestellt werden. In der genannten Kombi braucht es immer Sonne, also PV Leistung, die es im Winter im Zweifel über Wochen nicht gibt. 

Im Zusammenspiel mit dem Hyper und AC Laden sieht das anders aus. Der Ladezyklus kann per AC Laden sichergestellt werden. So schützt der Hyper auch vor Tiefentladen. Bei Unterschreiten eines definierten Ladezustandes startet der Hyper AC Laden und bringt den Akku auf den Level der Entladegrenze. Ein Pluspunkt, wenn das so funktioniert. Nach Erfahrung vieler User greift der Hyper erst sehr spät ein (1%). Das muss man aushalten.

Bei den ganz neuen Generationen SF8000Pro und 2400AC wird wohl regelmäßig kalibriert. Nachbaelchen Regeln ist etwas unklar. Es passiert einfach. 

# Manuelles Kalibrieren?

Zendure schlägt vor den Zyklus 100-0-100 zu machen. Wie das genau gehen soll? Unterstützt wird das ja nicht wirklich vom System (SF1200 und SF2000). Das Anfahren der 0% erschließt sich noch nicht und habe ich bei meinen beiden Akkus auch noch nicht gemacht.

Das Anfahren von 100% erscheint einfach. Hauseinspeisung stoppen und warten bis die 💯 erreicht sind.
