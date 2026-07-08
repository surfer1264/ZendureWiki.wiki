[Garantiebedingungen Zendure](https://www.zendure.de/pages/garantiebestimmungen?srsltid=AfmBOoqKKWFiZIfOpLyOEKR8VADArMpDb98_xKAHUJ2FbpV98rO_qftt)

[Zendure Download Center](https://www.zendure.de/pages/download-center)

---
**Achtung:** Dies ist eine private Zusammenstellung, ich kann daher keine Garantie für Vollständigkeit und Richtigkeit übernehmen. Redaktionelle Änderungen der Quelldaten und Erkenntnisse spiegeln sich hier nicht zeitnah wieder.

Stand: 1.5.2026

Dies ist nur eine Zusammenfassung der **wesentlichen** Leistungsparameter und Kompatibilitäten im Vergleich und ersetzt nicht die funktionale Sicht auf die Systeme:

|Hub| Ersch.-<br> jahr|AB 1000er, 2000er| AB 3000L | AB 3000X |Anzahl Akkus oder Zusatz- Akkus|AC Ausgangs- <br>leistung Hub (W) <br>netzgebunden|Akku integriert|PV DC Eingang|DC PV Leistung<br><sup>(*3)|Offgrid<br>Dauerlast|
|---|---|---|---| ---| ---|---| ---| ---|---|---|
|SF1200|2023|ja|nein|nein|4| 1200 W|nein| 2 MPTT| 1000W|nein|
|SF2000|2024|ja|nein|nein|4| 1200 W|nein| 2 MPTT| 1800W|nein|
|Hyper 2000|2024|ja|nein|nein|4| 1200 W|nein| 2 MPTT|1800W|nein |
|SF800|2025|ja|nein|nein|6| 800 W|nein|2 MPTT| 1200W|nein| 
|SF800Pro|2025|ja|nein|nein|5 <sup>(*4)| 800 W|1920Wh|4 MPTT|2640W|1000W| 
|SF800Plus|2025|ja|nein|nein|5 <sup>(*4)| 800 W | 1920Wh|2 MPTT|1500 W| nein|
|SF2400AC|2025|nein|nein|ja|6| 2400 W|nein|nein|n/a|2400W|
|SF1600AC+|2026|ja|ja<sup>(*1)|nein|5<sup>(*4)| 800 W (Standard) / 1400W/1600W <sup>(*Premium) |1920Wh|nein|n/a| 1400W, 1600W|
|SF2400AC+|2026| <sup>(*1)|ja|nein|5<sup>(*4)| 800 W (Standard) / <br>2400 W <sup>(*Premium)| 2400Wh|nein|n/a|2400W|
|SF2400Pro|2026 |<sup>(*1)|ja|nein|5<sup>(*4)| 800 W (Standard) / <br>2400 W <sup>(*Premium)| 2400Wh|4 MPPT|3000 W|2400W|

- (*1) Funktional kompatibel, jedoch abweichende Abmessungen (Nicht empfohlen von Zendure), und eingeschränkte Ladeleistung 
- (*Premium), anmeldepflichtig, Zitat Handbuch SF2400Pro: "Der Wechselrichter ist standardmäßig auf 800 W AC-Ausgangsleistung begrenzt. Wenn Sie diesen Wert erhöhen möchten, muss ein zugelassener Elektriker die Installation prüfen und die Einhaltung der geltenden Sicherheitsanforderungen bestätigen. Nach der Prüfung können Sie die Erhöhung auf 2400 W in der Zendure App beantragen."
- (*3) angeschlossene Panelleistung kann größer sein
- (*4) die Zahl gibt die Anzahl von Zusatzakkus an, zusätzlich zu dem bereits integrierten

---

|Akkutyp |Veröffentlicht|Kapazität (Wh)|Ladeleistung (W) |Entladeleistung (W)|Frosttauglich <br>(<0 Grad)|Bemerkung|
|---|---|---|---| ---|---|---|
|1000|2023|980| 800W Max|1200W Max| nein|
|2000|2023|1920| 1200W Max|1200W Max| ja|
|1000S|2024|980| 960W Max|1200W Max| ja|
|2000S|2024|1920| 1200W Max|1200W Max| ja|
|2000L|2026|1920|1200W Max|1200W Max|ja|
|3000X|2025|2880| 2880W Max| 2880W Max| ja|:bangbang: nur SF2400AC|
|2000X|2026|1920| 1680W Max| 1680W Max| ja|
|3000L|2026| 2880| 1680W Max| 1680W Max| ja|nur empfohlen für AC2400+ und SF2400Pro

- Im Verbund mehrerer Akkus sind am jeweiligen Hub auch höhere Entladeleistungen möglich.
- :bangbang: die **AB3000X** sind mit **KEINEM** der anderen Akkuserien kompatibel
- :bangbang: die **AB3000L** sind zwar technisch mit den alten Hubserien kompatibel (Stecker), fallen aber mit begrenzender Ladeleistung auf (ein Firmwareproblem??), und sollten daher nur mit den 2026er Hubgenerationen betrieben werden, siehe [Quelle](https://forum.zendure.com/d/22258/6), Ich habe daher bei den alten Hubs, ein klares NEIN gesetzt. Beim SF1600AC+ ist mir das noch etwas unklar, der scheint aber auch klar auf die alten Akkus getrimmt zu sein (Größe), Vorsicht also.
- [Zendure Akkuserie, Datenblätter](https://github.com/surfer1264/ZendureWiki/wiki/Zendure-Akkuserie), 
---

Feature | SolarFlow 2400 AC | SolarFlow 2400 AC+ (Neu)
-- | -- | --
PV-Eingänge | Keine | Keine
Max. AC-Ladeleistung | Bis 2400W | Bis 2400W
Konnektivität | WLAN / Bluetooth | Zusätzlicher RJ45 (kein Ethernet)
Batterie-Optionen | Fokus auf AB3000X (nutzt sonst kein anderer Hub) | Optimiert für AB3000L (neue L-Serie), AB3000X nicht nutzbar
Design / Form | Flach, eher für Regal/Boden | Kompakteres, teils vertikales "Stack-Design"
Off-Grid | Ja  | Ja, Notstromfähig (*1)
Kühlung||das Kühlsystem deutlich verbessert durch Bauform
Akku|nicht integriert|integriert

(*1) Bei Netzausfall schaltet das System innerhalb von 15 ms auf Batteriebetrieb um und versorgt die Last mit bis zu 2400 W max. (Zitat Handbuch aus SF2400Pro, im Handbuch des SF2400AC steht dieser Satz nicht)

---

## Links

[DownloadCenter](https://www.zendure.de/pages/download-center?srsltid=AfmBOoqOIOdBmOE4EQfv1CxSfPpFD-V4Ka3rdWPjNQV_MSnNRJ-SAqxA)

|Hub|Jahr|Link|
|---|---|---|
|SF1200|2023| [Link](https://cdn.shopify.com/s/files/1/0550/5312/3661/files/SolarFlow20230525_V8.pdf?v=1685080216)
|SF2000|2024| [Link]
|Hyper 2000|2024| [Link]
|SF800|2025| [Link]
|SF800Pro|2025| [Link]
|SF800Plus|2025| [Link]
|SF2400AC|2025| [Link]
|SF1600AC+|2026| [Link]
|SF2400AC+|2026| [Link](https://cdn.shopify.com/s/files/1/0550/5312/3661/files/SolarFlow_2400_AC_Plus__User_Manual_DE_20260122_removed_ebfc4821-8a16-4a24-81ef-c948da34491a.pdf?v=1770867412)
|SF2400Pro|2026| [Link](https://cdn.shopify.com/s/files/1/0550/5312/3661/files/SolarFlow_2400_Pro_User_Manual_DE_20260122_removed_029d5a1d-2417-486e-a826-87e6bc05d85b.pdf?v=1770867413)|