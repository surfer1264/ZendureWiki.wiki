# Allgemeines zu LiFePO4 Akkus 

## WICHTIG

Das wichtige vorweg: **Das BMS im ABxxxxx ermittelt nicht zuverlässig den State of Charge (SOC).**

Akkus brauchen eine sehr regelmäßige Kalibrierung auf 100%, daher ist die obere Ladegrenze auf 100% zu stellen.

Warum das so ist, versuche ich in diesem Beitrag zu erläutern.

Viele Hersteller setzen LiFePO4-Zellen ein. Die Grundprobleme sind identisch (also nicht Zendure-spezifisch!!). Die Kunst der Hersteller liegt darin, diese Problematik bestmöglich hinter guter Messtechnik und einem guten BMS zu verstecken. 

[Allgemeines zu Akkutechnologien](https://www.lion-care.com/ueberblick-ueber-wichtige-akku-typen-und-technologien)

[LifePO4 Good to know](https://www.redodopower.de/en/blogs/blogs/lifepo4-spannung-ladezustand-tabelle?srsltid=AfmBOoojBokaV-L6xHxy-LB78mQLPupqi0py84WydVZraGGTnfRYZ5Xo)

## Der Ladezustand (SoC)

Üblicherweise wird der Ladezustand (SoC = State of Charge) von Akkus über die Batteriespannung (Zellspannung) ermittelt.
Je höher die Nennspannung der Batterie, desto vollständiger ist die Batterie geladen und umgekehrt. Das funktioniert bei LiFePO4 so nicht ganz.

**Fakt1:** LiFePo Akkus haben aber eine extrem flache Lade und Entladekurve.

![Ladekurve](https://github.com/surfer1264/ZendureWiki/blob/main/LIFePO4_charge_discharge_diagram.svg.png)

Die Kurve kann stundenlang (je nach Belastung) auf dem gleichen Spannungslevel verweilen. Das bedeutet, der Spannungslevel allein reicht nicht, um den Ladezustand zu bestimmen.

Das folgende Bild (mein Akku) zeigt das eindrücklich. Akkuspannung konstant, SoC fällt. Die Akkuspannung taugt nicht zur SoC Bestimmung.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6459690f-f9e1-4f7b-9491-17c4ed965361" />


**Fakt2:** LiFePO-Zellen sind temperaturfühlig. Die Zellspannungen sind bei unterschiedlichen Temperaturen und gleichem Ladezustand eben nicht gleich. Den SoC nur aus der Spannung abzuleiten, reicht also auch hier nicht. Bei tiefen Temperaturen kann es zu stärkeren Spannungsabfällen kommen. 

<img width="600" alt="image" src="https://github.com/user-attachments/assets/4f80362d-49cf-4d90-b927-29cdb73e1fb1" />


**Fakt3:** Der Spannungslevel ist Lastabhängig. Große Entnahmen, großer Spannungsabfall. Kleine Entnahmen, kleiner Spannungsabfall. Beides im folgenden Bild gut ablesbar. Nutzt man den CT-Modus mit wechselnden Lasten, würde man auch dieses JoJo des Spannungslevel sehen. Normales Verhalten.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/014f936b-f2c2-4fbb-ab27-95aca365fa53" />

**Fakt4:** Die Zellchemie

In einem Akku sind viele Akkuzellen verbaut. Die Zellen in einer Batterie sind nie zu 100 % gleich. Aus diesem Grund sind einige Zellen früher voll aufgeladen bzw. entladen, als andere. Hier greift das BMS (Batteriemanagementsystem) (nur) im Ladevorgang ein und versucht einen Ausgleich herzustellen. Man unterscheidet hier passive Balancer und aktive Balancer.

Passive Balancer "verbrennen" über vorgeschaltete Widerstände an den Zellen Energie, die schon besonders gut geladen sind, bis die anderen Zellen aufgeholt haben. Das BMS misst dabei kontinuierlich die Zellspannungen.

Aktive Balancer verteilen die Energie von gut geladenen Zellen auf die noch schwachen Zellen aktiv.


**Fazit:**
Der Ladezustand einer Batterie wird beeinflusst von:
* Lade- und Entladeströmen, 
* der spezifischen Belastung (schnelles versus langsames Laden/Entladen), die Belastung hat Einfluss auf die Zelldrift
* Temperatur
* allgemeinen Umgebungsbedingungen und Zellchemie


**Mit ziemlicher Sicherheit wird der SoC über das Messen der Lade- und Entladeströme ermittelt**. Hierfür braucht es **gute (teure?) Messtechnik** im Akku. Beispiel: 10 Ah rein entsprechen einer Beladung von 25% (beim AB2000).

## Die Zendure Akkus
* Der AB2000 ist ein Akku mit (2 Lagen von) 15 klassischen 3,2V LiFePO4-Zellen (15*3,2V = 48V).
* Er hat eine Kapazität von 40Ah. (der AB1000 mit 20Ah)

  - AB2000/AB2000S/AB2000X: 20 Ah-Zellen in 15S2P-Konfiguration
  - AB2000L (neu): 40 Ah-Zellen in 15S-Konfiguration

* Der Zellabgleich wird über einen **passiven Balancer** beim Ladevorgang hergestellt, Wichtig ist, dass der Zellabgleich nur erreicht wird **beim Aufladen** auf 100%.
* Der Akku ist wintertauglich, hier geht es zum [Wintertest (externer Link)](https://www.smartzone.de/zendure-ab2000-akku-test/)

<img width="600" height="442" alt="image" src="https://github.com/user-attachments/assets/9012f703-78b8-4ccd-ab5f-2fe3d13320d0" />


Das BMS des Akkus ist durchschnittlich:
* Es verhindert das Überladen. Die obere Zellspannung von 3,6 V ist so eine magische Grenze, einige User haben auch schon 3,65V (volMax) gesehen haben.
* Es orchestriert den Zellabgleich. (Nicht besonders effizient, mglw. zu schwach ausgelegt, lässt sich an der Zelldrift erkennen.)
* Es verhindert (nach Erfahrung vieler Nutzer) nicht effektiv die Tiefentladung.

### Größte Schwäche des AB2000
Das BMS ermittelt **nicht zuverlässig** den State of Charge (SOC).
Der SoC wird messtechnisch/ rechnerisch ermittelt. **Dies leider nicht sehr genau**. 
Insbesondere werden kleine Lade-/Entladeströme offensichtlich nicht erfasst (und gehen damit nicht in die SoC Bewertung ein)
Zellspannungen werden nur an den oberen und unteren Ladepunkten bzw. Entladepunkten in die Bewertung des SoC einbezogen.

#### Auswirkungen

- Wenn kleine Ladeströme nicht erfasst werden, ist der Ladezustand des Akkus besser als sein SoC (unkritisch)
- Wenn kleine Entladeströme nicht erfasst werden, ist der Ladezustand schlechter als sein SoC (gefährlich)

Besonders die AC-fähigen Hubs (Hyper, SF800...) sind von den **negativen Wirkungen** betroffen.
Die Hubs schalten z.B. nachts bei Erreichen der Entladegrenze nicht ab, werden aber weiterhin von den Akkus versorgt. Diese geringen Entladeströme werden aber nicht registriert. Der SoC verharrt auf einem Wert, obwohl der Ladezustand der Akkus kontinuierlich abnimmt. 


**Fakt:** Das bedeutet insbesondere nach langen Dunkelphasen oder sehr unterschiedlichen Lastphasen (Laden und Entladen) **verliert der SoC extrem an Genauigkeit**. Ein Problem, das verstärkt im Winter zu Tage tritt.

Wir wirkt sich das ganze aus? 

**Auswirkung 1:**

* Der SoC fällt von 30% auf 0%
* Der SoC steigt von 80% auf 100%

Diese Sprünge werden oft von Nutzern beobachtet. (siehe auch [Lademanagement und Kalibrierung](https://github.com/surfer1264/ZendureWiki/wiki/Lademanagement-und-Kalibrierung))

Bestimmte Zellspannungslevel (Überschreitung/Unterschreitung) werden zur Neubewertung des SoC herangezogen. Genau hier kann man dann die Sprünge beobachten. Z.B. werden 3,5V nur beim Laden erreicht. Der SoC sollte da schon über 90% anzeigen.

**Auswirkung 2:**

Ich kann öfters beobachten, dass **kleine Ladeströme (vermutlich auch Entladeströme) nicht registriert werden**. Der SoC fällt über Tage leicht, während die Zellspannungen steigen (leicht). Ein Widerspruch in sich. 

Offensichtlich werden Lade-/Entladeströme nicht genau genug erfasst. [Warum man mit dem SoC nicht rechnen darf!](https://github.com/surfer1264/ZendureWiki/wiki/Warum-man-mit-dem-SoC-nicht-rechnen-darf)

**Auswirkung 3:**

Obwohl eine Ladegrenze eingestellt ist, wird diese plötzlich nach unten durchbrochen. Eben steht der SoC noch bei 15%. Kurze Zeit später fällt er auf Null. Offensichtlich hat das BMS auf Grund der Unterschreitung der minimalen Zellspannung den SoC neu bewertet. Die **konfigurierte Entladegrenze** hilft wenig, wenn der Vergleichswert (SoC) nicht korrekt ermittelt werden kann.

**Auswirkung 4:**

User schreiben: "Mein AB2000 meldet einen SoC von 50%, müsste also ca. 1,0kwh laden, lädt aber schon 1,5kwH und ist immer noch nicht voll. Was soll ich tun?" Antwort: Warten!

Oder: “Der Akku meldete 50% und schaltete nach 0,5kwH Ladung in den Bypass. Hat der AB2000 jetzt Kapazität verloren?” Antwort: Nein!

Ein **inkorrekter SoC kann nicht als Referenzpunkt für derartige Berechnungen genutzt werden** und führt deshalb immer wieder zu Verwirrung.

**Wiederholung: Das BMS ermittelt nicht zuverlässig den State of Charge (SOC).** Die Messtechnik in den Zendure Akkus ist nicht auf Genauigkeit getrimmt.


### Kalibrierung, Laden auf 100%
Um den SoC wieder genau zu machen, braucht es den Zellausgleich und das Herstellen der maximalen Zellspannung, also Laden auf 100%. 

Viele User setzen die Ladegrenze auf 90% oder 95% oder 98%. Dies ist zwar positiv für die Lebensdauer, aber erfüllt **NICHT** den Zweck des Zellabgleichs. Denn wie real sind 90% nach wenigen Tagen eines Hin und Her‘s? 

Einen Blick in die Kalibrierung und Ladekurve findet Ihr unter folgendem Link: [Lademanagement und Kalibrierung](https://github.com/surfer1264/ZendureWiki/wiki/Lademanagement-und-Kalibrierung)

### Empfehlungen 
Aus diesem Verhalten heraus ergeben sich Empfehlungen, insbesondere für die kalte und dunkle Jahreszeit.

* Entladegrenze **mind. 30% (im Winter oder höher)**, ihr vergrößert damit die Reserve nach unten. Im Sommer kann dieser Wert gerne bei 15% stehen. Eigentlich geht es darum, die Zellspannung dauerhaft über 3,1V zu halten, diese wird aber in der App nicht zur Anzeige gebracht. 
* Der Betriebsmodus spielt auch eine Rolle für die Genauigkeit des SoC. Konstantes Laden/Entladen ist besser als der Flippermodus. Ständige Micro Lade- und Entladezyklen (Smart CT forciert das) beschleunigen unausgewogene Zellspannungen und foppen das BMS schneller, als ein **kontinuierliches Laden und Entladen**,
* **regelmäßiges Aufladen auf 100%** ermöglichen, (im Sommer kein Ding, im Winter muss man sich ggf. mal kümmern)
* den Akku im Winter **verpacken (Thermobox)** ist hilfreich aber nicht notwendig für das interne Temperaturmanagement ([Link](https://amzn.eu/d/94CFyX5) )
* die AB1000 (im Gegensatz zu AB1000S) im Winter reinholen, wenn mit viel Minusgraden zu rechnen ist.
* Hub Abschalten nachts, statt Entladung nur beenden.
* hier für mehr Details vorbei schauen [Winterbetrieb](https://github.com/surfer1264/ZendureWiki/wiki/Winterbetrieb-Reloaded)

### Alternative Empfehlungen
All diese Empfehlungen verhindern nicht, dass der SoC ungenau ist und bleibt. Es verbleibt viel Unsicherheit. 
Wer hierfür Zeit hat, sollte sich die Zellspannungen organisieren, die standardmäßig von Zendure nicht in der App mitgeliefert werden. Nur die untere Zellspannung gibt den ehrlichen Blick auf den Gesundheitszustand des Akkus wieder.

- der schnellste Weg: Überwachung mit [MQTT Explorer](https://github.com/surfer1264/Zendure-Stuff/wiki/MQTT-Explorer-an-Zendure-anbinden)
- eine wenig mehr Komfort: Überwachung über ein [Shelly Device](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen) mit Signalisierung
- der Luxusweg: Überwachung mit [HomeAssistent](https://github.com/surfer1264/Zendure-Stuff/wiki/AB2000-Überwachung-mit-HA-und-NodeRed)
