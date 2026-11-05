#Winter-Energiecheck 

Den Artikel habe ich bereits letztes Jahr 2025 veröffentlicht. Mit leichten Anpassungen haue ich den noch mal raus.

**FÜR ALLE NEULINGE, die Ihren ersten Winter mit den Zendure-Systemen erleben.**

Was findet Ihr Hier?

1) Gefahren
2) (mögliche) Maßnahmen
3) Akkumaterie
4) meine Maßnahmen

----

## die Winterfrage
"Was mache ich mit meinen Akkus im Winter?" ist die immer wiederkehrende wichtige Frage jedes Jahr.

Kein PV-System da draußen ist gleich und daher sind die Empfehlungen auch sehr unterschiedlich.

## 1. Gefahr

Kleine Lade- und Entladeströme werden von der Messtechnik in den Akkus nicht erfasst. Das BMS bewertet den SoC nur, er ist kein Messwert. Der SoC als Bewertungsgröße ist im Winter daher kein zuverlässiges Instrument.

- Wenn kleine Ladeströme nicht erfasst werden, ist der Ladezustand des Akkus besser als sein SoC (**unkritisch**)
- Wenn kleine Entladeströme nicht erfasst werden, ist der Ladezustand schlechter als sein SoC (**ggf. kritisch**)

**🟥 Tiefentladung**.
Besonders betroffen sind SF1200 und SF2000, da sie keine AC-Lademöglichkeit haben. 
Akkus werden bei einem bestimmten Entladezustand nicht mehr erkannt. GameOver. 

**Weniger (hoffentlich gar nicht) betroffen** sind die Systeme mit Hyper, SF800. SF2400x etc. mit AC-Ladefunktion. Der Hub greift bei einem (tiefen) Ladezustand (1%) ein und lädt die Akkus bis zur unteren Entladegrenze auf. Dieses **Notfallladen** startet erst sehr spät( SoC ca. 1%, minVol ca. 2,7 V). 

Alle Solarflows haben einen Eigenverbrauch, **der aus dem Akku bedient wird.**

Bei wenig PV Leistung und natürlich insbesondere an langen dunklen Wintertagen schlägt der negative SoC Fehler verstärkt zu. Die zwei folgenden Bilder eines Hyper-Users zeigen das eindrucksvoll, 3V Zellspannung ist als (fast) LEER zu betrachten, trotzdem zeigt der SoC die ganze Zeit ca. 25% an. Erst im Bereich von 2,7V bis 2,8V greift der Tiefentladeschutz beim Hyper (gut so) und wird der SoC auf 0% vom BMS korrigiert. Ohne die AC-Ladefähigkeit (hier des Hypers) wären die Akkus vermutlich in kürzester Zeit hinüber.

<img width="400" alt="1766832092-761097-bildschirmfoto-vom-2025-12-27-11-27-28" src="https://github.com/user-attachments/assets/d6ecb986-688f-4ba1-97d0-f9fd12197bc0" />
<img width="400" alt="1766832157-571712-bildschirmfoto-vom-2025-12-27-11-27-14" src="https://github.com/user-attachments/assets/8fb734eb-7de6-4574-8b0f-28f3d39ccd1f" />

### Einflussfaktoren
Was beeinflusst das Akkuverhalten?

- Werden die Akkus drinnen frostfrei betrieben? 🆚 überwintern die Akkus draußen?
- Werden die Akkus von einer übergeordneten großen PV Anlage regelmäßig versorgt? 🆚 sind die Akkus Teil eines kleinen/einfachen BKWs.
- Gibt es AC-Lademöglichkeit (Hyper, SF800, SF2400x .....) 🆚 oder eben nicht (SF1200/2000)?
- Ist genug PV Leistung vorhanden, um die Akkus im Winter voll zu bekommen 🆚 muss ich mich um Kalibrierung kümmern ? 
- Kann ich meine Akkus mit anderen Mitteln (ioBroker, HomeAssistent etc.) überwachen 🆚 muss ich mich auf die Zendure App und den SoC Level verlassen?
- Betriebsmodus (kont. Laden tagsüber und Entladen nachts 🆚 mehrfache kurze Lade- und Entladezyklen auch tagsüber)

**🟥 Wichtig** Der State of Charge (SoC, Ladezustand) der Akkus ist keine zuverlässige Größe (siehe oben). 25% können auch nur 5% sein nach mehreren Tagen Dunkelflaute. Gerade die Akkus an Systemen ohne AC-Lademöglichkeit sind absturzgefährdet (Tiefentladung).

**🟥 Wichtig** Der Betriebsmodus spielt im Winter eine große Rolle. Wenn die PV Leistung dauerhaft unter den Haushaltsanforderungen liegt, dann zwingt man die Akkus in den Betrieb an der unteren Ladegrenze. Das sollte man vermeiden.

## 2. Maßnahmen

Alle Maßnahmen KANN man machen, MUSS man aber nicht machen, sind abhängig von den Einflussfaktoren und Hubtypen und euren Möglichkeiten der Überwachung.

### Empfehlungen des Herstellers

🟨 https://forum.zendure.com/d/21233 (Januar 2026)

### Entladegrenze

**🟥 Wichtig** Eine Abschaltfunktion haben die neueren Generationen (Hyper, SF800 & Co.) nicht (mehr). Die Entladegrenze **stoppt NUR die Entladung**. Der **Hub braucht aber weiter Energie** und holt diese aus dem Akku. Der Soc verliert weiter. (siehe Bilder oben). Das System kann also unter die eingestellte Ladegrenze absinken.

Daher die Entladegrenze hochsetzen (z.B.: auf 50%, 30% Minimum):
- das schafft Reserve nach unten (weit weg von Tiefentladung)
- erhöht die Chance an "guten" Tagen die 100% zu erreichen (Kalibrierung)


Den SF1200/SF2000 nachts bei Erreichen der Entladegrenze **Abschalten** lassen (und nicht nur **Entladung stoppen**). Diese Funktion gibt es **nur** in den SF1200/2000.

Die Hubs der neuen Generation haben **AC-Ladefunktionen**. Diese schützen die Akkus vor einer Tiefentladung. Diese Funktion greift aber erst sehr spät ein (1% Ladestand bei den Hypers, letzter Rettungsanker). Ich würde daher auch bei diesen Hubs immer empfehlen, die Entladegrenze hochzusetzen. Man verschenkt nix, aber erhöht die Chance auf 100%.

**Geeignet für:** alle Hubtypen 

### Abbauen/Einlagern
Der PV-Ertrag zw. guten und schlechten Monaten kann sich um den Faktor 10 unterscheiden. Die großen Akkupacks voll zu bekommen ist dann unwahrscheinlich. Wenn auch das Hochsetzen der unteren Entladegrenze keine vollen Akkus bringt, dann kann das Einlagern/ Abbauen eine gute Idee sein. Hier müsst Ihr einfach mal in Eure vergangenen Statistiken schauen und ein wenig rechnen. Wieviel Akku ergibt noch Sinn?

**🟥 Wichtig** erst Akkus auf 100% bringen, leicht Entladen auf unter 80% bis max. 60%, erst dann Einlagern (trocken und frostfrei über 10 Grad). In diesem Modus sollten sie drei Monate gut verweilen können (Mitte November bis Mitte Februar). Der Februar kann manchmal schon ein Top-Monat sein (in 2025 war er es) für einen erneuten Anschluss. (Meine persönliche Erfahrung mit einem AB1000S im Winter 2025/26: keine 5% in 4 Monaten, zwischendurch mal Prüfen!)

**Beispiel**: Von 4 Akkus zwei einzulagern und bei den verbleibenden die Entladegrenze auf 50% zu setzen, kann eine gute Winterstrategie sein.

**Geeignet für:** vor allem für die nicht AC-fähigen Hubtypen SF1200 und SF2000

### AC-Laden
Mit **AC-Laden** kann man das Laden **auf 100%** **sicher regelmäßig (1x pro Woche)** erzwingen. Die Kalibrierung hilft den SoC genauer zu halten und schützt vor Überraschungen. Auch hier: die Entladegrenze würde ich hochsetzen, trotzdem (auch um Zeit zu gewinnen).

Tipp: Mit Hone Assistent & Co lässt sich das automatisieren.

**Geeignet für:** alle mit AC-Ladefähigkeit (also nicht SF1200 und SF2000)

### Manuelles Kalibrieren
- Hauseinspeisung stoppen und solange laden bis **die 100%** erreicht sind
- Ladekabel verwenden (Zendure bietet eins an), dass man statt Panels an den Hub anschließt und damit den Akku **auf 100%** bringt.

**Geeignet für:** SF1200 und SF2000

### Thermobox oder Selbstbaulösung oder externe Heizung
Akkus können nur geladen werden, wenn die Zelltemperatur im PLUS Bereich liegen. Sind die Zelltemperaturen negativ, startet die Heizung im Akku (bei SF1200/2000 NUR mit PV-Leistung, bei Hyper und SF800 und Co. wird auch AC zum Heizen benutzt) und bringt die Akkutemperatur auf ca. 8Grad.

Wer seine Akkus draußen angeschlossen lässt, kann die Akkus in eine **Thermobox** verlagern (manche nehmen einen alten Kühlschrank oder bauen selbst). Bis zu 15 Grad Unterschied kann das ausmachen und die Akkus rutschen eher selten in den Negativ-Bereich, sie sind dann einfach schneller ladebereit, denn das Laden beginnt erst bei Plustemperaturen (im Akku).

**🟥 Wichtig** Die **AB1000** haben keine Heizfunktion und verweigern das Laden bei negativen Temperaturen (im Akku). Die AB1000 daher im Winter reinholen oder gut schützen vor negativen Temperaturen.

**Externe Heizung**: Der Vollständigkeit halber kann das ein Überwintern der Akkus (auch der AB1000) in der Kälte ermöglichen.

**Geeignet für:** unabhängig vom Hubtyp, hier gehts nur um die Akkus.

<img width="300" alt="1763818941145" src="https://github.com/user-attachments/assets/0d6098fa-da22-46a9-8bac-e2cad73b6e08" />
<img width="300" alt="1766671376-641936-image" src="https://github.com/user-attachments/assets/d533d283-c663-48a3-be74-b2d6cc5f27d9" />

### Externe Überwachung

Sehr zu empfehlen

- Home Assistent: [Hier](https://github.com/surfer1264/Zendure-Stuff/wiki/Das-Node-Red-Projekt) (Aufwand)
- Shelly-Multi-Device-Controller [Hier](https://surfer1264.github.io/Zendure-Stuff/szscs/)

bietet die Möglichkeit die **Zellspannungen** der Akkus zu sehen. Man hat einfach mehr Kontrolle.

Die **Zellspannungen** sind ein besseres **Überwachungsinstrument** als der State of Charge (SoC).
**Nur die Zellspannungen sprechen die Wahrheit über den Zustand des Akkus**. Werte unterhalb von 3,1V sollten eher vermieden werden.

Wer sich in dem Heimautomatisierungsumfeld bewegt, kann scriptgesteuert 
- die Entladung der Akkus stoppen
- das Akkuprioriätsladen erzwingen
- sich Warnmails zuschicken lassen in kritischen Situationen
- etc. 

Für Interessierte habe ich hier ein [Linkliste](https://github.com/surfer1264/Zendure-Stuff/wiki/Linksammlung) zusammengestellt:

**Geeignet für:** alle Interessierten an Automatisierungsframeworks

## 3. Einblick in die Akkumaterie

Wer etwas tiefer in die Details der Akkus einsteigen will, kann das hier in meinem [Wiki](https://github.com/surfer1264/ZendureWiki/wiki) tun.

### Bewertung der Zellspannungen

Bewertung

- Zellspannung 3,50...3,60 V => 100%, Kalibrierung
- Zellspannung 3,35...3,50 V => NICHT VOLL, LADEN, LADEN, LADEN
- Zellspannung 3,10...3,35 V => Betriebsbereich Laden/Entladen
- Zellspannung 2,70...3,10 V => ENTLADEN; kurz vor Leer bis GANZ Leer, (unter 3V vermeiden)
- Zellspannungen darunter => Wollen wir auf keinen Fall haben


## 4. Meine eigenen Maßnahmen

- 🟩 Shelly-Multi-Device-Controller [Hier](https://surfer1264.github.io/Zendure-Stuff/szscs/) läuft bei mir
- 🟩 Watchdog: meldet Unterspannung
- 🟩 minSoc der Akkus: 40% ab November bis Februar.
- 🟩 Ladehysterese: 20% (nur mit Shelly-Multi-Device-Controller: Die Akkus müssen mind. um 20% geladen werden, bevor sie in die Entladung einbezogen werden.
- 🟩 Ich baue Akkukapazitäten ab, die sowieso nie voll werden
- 🟩 die verbleibenden Akkukapazitäten ziehen in eine Thermoboxumgebung um.


----

🟥 Wichtig  
🟨 Hinweis  
🟩 OK





