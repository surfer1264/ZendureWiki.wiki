# Eine typische Ladekurve

![Screenshot 2025-11-30 163709](https://github.com/user-attachments/assets/fab5fe45-954d-4cd5-86b3-37dfa80abc11)


Das obige Bild zeigt die typischen Phasen eines LifePO4 Akkus
- das Laden startet gegen 07:30 und die Zellspannungen erreiche sehr schnell die 3,3V (SoC erst bei 20%)
- ab 3,4V geht's schnell in Richtung 100%, wenn die Ladeleistung hoch bleibt
- bei ca. 3,55V sind die 100% erreicht
- da Bypass hier "Automatisch ein", wird der Akku "abgeklemmt" von der Ladespannung und beruhigt sich in Richtung 3,3V (ohne jegliche Lade-/Entladeleistung)
- Wenn der Akku entladen wird bewegt sich die Spannungskurve im Bereich von 3,3V bis 3,1V in Abhängigkeit von der Entladeleistung ziemliche linear nach unten und stoppe bei der unteren Entladegrenze (hier 13%). Die Spannung erholt sich nach dem Standby auf 3,15V. 


Die Kalibrierung erfolgt bei der maximalen Ladespannung. Diese liegt bei ca. 3,55V bis 3,6V einer Zelle. Folgendes Bild zeigt eine typische Ladekurve.

Der passive Balancer versucht alle Zellen auf dieses Niveau zu bringen. Dieser Schritt ist gegen 13:00 erreicht. Das gelingt nicht perfekt wie man an der Differenz der beiden Kurven _maxVol_ und _minVol_ erkennt. 

Gegen 12:30 kann man schön sehen, wie der State of Charge (SoC) einen Sprung um gut 20% nach oben macht.
Wie mehrfach beschrieben ist das BMS des AB2000 nach längeren Dunkelphasen und längerer Nicht-Kalibrierung und diversen Mikro-Lade- und Entladezyklen nicht mehr in der Lage den Ladezustand exakt zu bestimmen. Die Zellspannung wird mit in die SoC Bewertung einbezogen bei Überschreiten eines bestimmten Wertes. Diese Sprünge sind nicht zu vermeiden und damit keine Besonderheit.

Um 13:00 ging der SF1200 in den [Bypass](https://github.com/surfer1264/ZendureWiki/wiki/ByPass) über. Der Akku wird von der Ladespannung getrennt. Der Spannungslevel fällt in Folge auf ca. 3,33V ab, ohne das eine Entladung stattfindet. (Auch das ist ganz normal)

Gegen 16:00 wird der [Bypass](https://github.com/surfer1264/ZendureWiki/wiki/ByPass) beendet. Der Entladevorgang setzt ein. 

Ein Blick auf die letzten knapp zwei Stunden in der Grafik zeigt, dass die Zellspannung waagerecht verläuft, während die Kapazität um 10% sinkt. Das BMS errechnet/ misst die Kapazität (SoC) anhand der abfließenden Ströme, die Spannung kann hier nicht verwendet werden, weil in dieser Phase konstant. 

![Ladekurve](https://github.com/surfer1264/ZendureWiki/blob/main/Ladekurve.PNG)

# Laden auf 100%
Das Laden auf 100% kalibriert den Akku. Das ist wie ein Reset.

Tatsächlich habe ich das Laden auf 100% selbst noch nie erzwungen, da mir der Blick auf die Zellspannung viel Sicherheit bietet.

Ohne das Wissen um die Zellspannung ist das allerdings ein wenig wie Blindflug, dann bringt das Laden auf 100% einfach Sicherheit. Im Winter kann das lange dauern. Maßnahmen zum Beschleunigen sind dann: 

* Hauseinspeisung stoppen.
* Jegliche Energiemodi deaktivieren. 
* Die Entladegrenze sollte auf 50% gehen.
* Manche nutzen ein externes Ladegerät (gibt es bei Zendure, ich halte davon nix)
* Hyper Nutzer können AC Laden einsetzen.

**Übrigens** das Laden auf 100% kann auch mal (gefühlt) lange dauern. Da der SoC nicht korrekt berechnet wird (ich wiederhole mich hier), kann die Anzeige schon mal bei 99% stehen (obwohl sie real nicht bei 99% ist) und dann lädt der Akku und lädt und lädt. **_Akku voll_** wird durch die erreichte Ladespannung von knapp unter 3,6 V bestimmt. Der passiver Balancer orchestriert den Zellabgleich.
Ein SoC von 99% und einer Zellspannung _volMax_ von 3,4V ist eben nicht (fast) voll. Das sieht man allerdings nur, wenn man die Zellspannung auch kennt. 3,4V sind vielleicht erst 90% und das begründet dann auch das lange Warten auf 100%.

**Übrigens** Um so mehr Akkus, um so länger kann der Sprung von 99% auf 100% dauern, beobachten User. Auch hier: WARTEN
Schaut Euch hier die Details an: [Laden auf 100% im Detail](https://github.com/surfer1264/ZendureWiki/wiki/Laden-auf-100%25-‐-Details)

**Übrigens** das passiert auch:

User schreiben: "Mein AB2000 meldet einen SoC von 50%, müsste also ca. 1,0kwh laden, lädt aber schon 1,5kwH und ist immer noch nicht voll. Was soll ich tun?" Meine Antwort: Warten!

Ich hatte den gegenteiligen Effekt: Der Akku meldete 50% und schaltete nach 0,5kwH Ladung in den Bypass.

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



# Automatik?
In Zusammenarbeit mit einem SF1200 oder SF2000 gibt es keine automatische Prozedur zur Kalibrierung des Akkus. Die Hubs stoßen das nicht an und der Akku von allein schon mal gleich gar nicht.

Der Grund ist ganz einfach. Das schnelle Laden auf 100% kann im Winter nicht sichergestellt werden. In der genannten Kombi braucht es immer Sonne, also PV Leistung, die es im Winter im Zweifel über Wochen nicht gibt. 

Im Zusammenspiel mit dem Hyper und AC Laden sieht das anders aus. Der Ladezyklus kann per AC Laden sichergestellt werden. So schützt der Hyper auch vor Tiefentladen. Bei Unterschreiten eines definierten Ladezustandes startet der Hyper AC Laden und bringt den Akku auf den Level der Entladegrenze. Ein Pluspunkt, wenn das so funktioniert. Nach Erfahrung vieler User greift der Hyper erst sehr spät ein (1%). Das muss man aushalten.

# Manuelles Kalibrieren?

Zendure schlägt vor den Zyklus 100-0-100 zu machen. Wie das genau gehen soll? (Soll ich daneben sitzen?). Unterstützt wird das ja nicht wirklich vom System (SF1200 und SF2000). Das Anfahren der 0% erschließt sich mir noch nicht und habe ich bei meinen beiden Akkus auch noch nicht gemacht.

Das Anfahren von 100% erscheint einfach. Hauseinspeisung stoppen und warten bis die 100 erreicht sind.
