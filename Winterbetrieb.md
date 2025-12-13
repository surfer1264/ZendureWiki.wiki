
## Was macht der Akku bei Minusgraden?

Ein Aufladen der AB2000/2000S/2000X/1000S bei negativen Temperaturen (im Akku) erfolgt erst, nachdem die interne Erwärmungsfunktion den Akku auf ca. 8 Grad gebracht hat.

**Achtung:** Die AB1000 haben keine Heizungsfunktion.

Die [Selbsterwärmungsfunktion](https://github.com/surfer1264/ZendureWiki/wiki/Winterbetrieb#heizung) bringt das Innere des Akkus in den Plusbereich. 

Dies erfolgt bei Hubs ohne AC-Ladefähigkeit nur mit PV Leistung. Bei Hubs mit Ladefähigkeit wird die Heizung von AC versorgt. **Der Ladevorgang selbst startet nur im Plusbereich des Akkus**. Die Erwärmungsfunktion bringt das Innere auf +8 Grad. Erst danach startet die Ladefunktion. Erwärmen und Laden erfolgt nicht parallel.

Bei den AC-fähigen Geräten wird die Akkuheizung über die PV-Leistung bedient, wenn tatsächlich genügend Leistung vorhanden ist. Ansonsten wird vorwiegend auf das AC-Netz zugegriffen.

**Zusammengefasst für die Hubs OHNE AC-Fähigkeit: Keine PV Leistung => keine Erwärmung. Keine Plusgrade (im Akku) => keine Ladung.**
Die Hubs mit AC-Ladefähigkeit haben da mehr Möglichkeiten.

Die Betriebsbereiche sind wie folgt definiert: 

* Ladetemperatur `0℃~55℃`
* Entladetemperatur `-20℃~60℃`
* Automatische Selbsterhitzungsfunktion `-20℃~0℃`

Die Heizung wird **nicht** mit Akkuenergie betrieben, sondern nur mit Energie von den Panels ( oder von AC).


## Wie betreibt man den Akku im Winter?

**Wiederholung**: Das BMS ermittelt nicht zuverlässig den State of Charge (SOC)! [Grundlagenwissen](https://github.com/surfer1264/ZendureWiki/wiki/Der-AB2000)

**Damit funktioniert auch die eingestellte Entladegrenze nicht immer korrekt.** Ein schneller Spannungsabfall führt offensichtlich im BMS zu einer Neubewertung des SoC, der eben mal schnell von 30% auf Null fallen kann, wie oft geschrieben wird von Usern.

**Was kann man tun?**

**Ein Tipp vorweg:** 
Überflüssige Akkukapazität abbauen (vorher auf 100% Laden, auf 80% Entladen und ab in den warmen Keller), Warum sollten 3 oder 4 AB2000 im Winter draußen stehen, wenn sie nie voll werden. Aber der eine, der stehen bleibt, wird eben bestmöglich bedient.

siehe hier [Winterbetrieb Reloaded](https://github.com/surfer1264/ZendureWiki/wiki/Winterbetrieb-Reloaded#maßnahmen)

## Überwachung

Auf Grund der Unzuverlässigkeit des SoC überwache ich die minimale Zellspannung.

Hierzu gibt es verschiedene Methoden:

[MQTT Explorer](https://github.com/surfer1264/Zendure-Stuff/wiki/MQTT-Explorer-an-Zendure-anbinden) (very easy)
 
[Shelly Script](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen) (easy)
 
[Home Assistent](https://github.com/surfer1264/Zendure-Stuff/wiki/AB2000-Überwachung-mit-HA-und-NodeRed) (etwas Aufwand)

[iobroker (Windowspaket), Zendure Integration](https://www.iobroker.net) (etwas Aufwand)

Der wirkliche Mehrwert dieser Überwachung ist, dass man seinen Akku wirklich kennenlernt. Wie verhält sich der Akku in dem Umfeld bei den entsprechenden Betriebs- und Lastbedingungen. **Diese machen wirklich den Unterschied.** Das macht es kompliziert.


Folgendes Bild gibt den Status des Akkus im Januar 2025 wieder. Zwei Werte werden hier angezeigt.
Der SoC Level in % (linke Skala) und die minimale Zellspannung in Volt (rechte Skala) täglich eine Stunde nach Sonnenaufgang.
Falls der Akku an einem Tag auf 100% geladen werden konnte, werden stattdessen diese Werte angezeigt.

Aus der Kurve lässt sich ableiten:

* Wie oft der Akku die 100% ereicht hat (3 mal)
* welche Entladegrenze aktiv war (anfangs 40%, später 35%)
* wie die Zellspannung sich am Morgen verhält (mein System ist nachts immer AUS, wenn Entladegrenze erreicht, was im Winter fast täglich der Fall ist.) Die untere Zellspannung lag keinen Tag unter 3,2V. Das ist Komfortzone! Genau da will ich den Akku haben. 


![Akkustatus](https://github.com/surfer1264/ZendureWiki/blob/main/akkustatus.jpg)

## Thermobox und Temperatur

**Bild** zeigt die Temperaturkurve meines Akkus (eingepackt in einer Thermobox) im Vergleich zur Außentemperatur (ein Netatmo-Sensor). Differenz fast bei 15 Grad (im Betrieb des Akkus).

Externe Heizmatte? Habe ich nicht vermisst, halte ich auch nicht für sinnvoll bei den AB2000/2000S/1000S. Die können das ohne fremde Hilfe.

![Bild4](https://github.com/surfer1264/ZendureWiki/blob/main/Bild4_HA.jpeg)

## Heizung

### SF1200/SF2000

Anbei eine Kurve, die zeigt, was das System macht, wenn die Frostgrenze unterschritten werden.

* Panel 1 startet 08:20 mit fast 100W, Tendenz steigend,
* Der Akku hat 2 Grad und wird geladen. (draußen minus 10 Grad)
* 08:50 fällt die Akkutemperatur auf 0 Grad.
* Die Einspeisung wird gestoppt, das Laden des Akkus wird gestoppt.
* Mit ca. 70W (siehe Panel1 Kurve) wird nun die AB2000 Heizung angeworfen.
* Nach 20 Minuten sind 8 Grad im Akku erreicht , d.h. ca. 23Wh wurden aufgewendet.
* 09:10 nimmt das System seine Arbeit wieder auf. Heizen beendet.
* Die Einspeisung startet, das Laden des Akkus startet wieder.

![Heizung](https://github.com/surfer1264/ZendureWiki/blob/main/Heizung.JPEG)

### SF800/Hyper

Bei den AC fähigen Geräten wird die Akku Heizung über die PV Leistung bedient, wenn tatsächlich genügend Leistung vorhanden ist. Ansonsten wird vorwiegend auf das AC Netz zugegriffen.

Siehe hier: https://forum.zendure.com/d/20744
