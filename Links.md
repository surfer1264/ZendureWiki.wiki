[Garantiebedingungen Zendure](https://www.zendure.de/pages/garantiebestimmungen?srsltid=AfmBOoqKKWFiZIfOpLyOEKR8VADArMpDb98_xKAHUJ2FbpV98rO_qftt)

---

Dies ist nur eine Zusammenfassung der **wesentlichen** Leistungsparameter und Kompatibilitäten im Vergleich und ersetzt nicht die funktionale Sicht auf die Systeme:

|Hub| Ersch.-<br> jahr|AB 1000er, 2000er| AB 3000L | AB 3000X |Anzahl Akkus oder Zusatz- Akkus|AC Ausgangs- <br>leistung Hub (W) <br>netzgebunden|Akku integriert|PV DC Eingang|DC PV Leistung<br><sup>(*3)|Offgrid<br>Dauerlast|
|---|---|---|---| ---| ---|---| ---| ---|---|---|
|SF1200|2023|ja|<sup>(*1)|nein|4| 1200 W|nein| 2 MPTT| 1000W|nein|
|SF2000|2024|ja|<sup>(*1)|nein|4| 1200 W|nein| 2 MPTT| 1800W|nein|
|Hyper 2000|2024|ja|<sup>(*1)|nein|4| 1200 W|nein| 2 MPTT|1800W|nein |
|SF800|2025|ja|<sup>(*1)|nein|6| 800 W|nein|2 MPTT| 1200W|nein| 
|SF800Pro|2025|ja|<sup>(*1)|nein|5 <sup>(*4)| 800 W|1920Wh|4 MPTT|2640W|1000W| 
|SF800Plus|2025|ja|<sup>(*1)|nein|5 <sup>(*4)| 800 W | 1920Wh|2 MPTT|1500 W| nein|
|SF2400AC|2025|nein|nein|ja|0| 2400 W|2400Wh|kein||2400W|
|SF1600AC+|2026|ja|<sup>(*1)|nein|0| 800 W (Standard) / 1400W/1600W <sup>(*Premium) |1920Wh|kein|| 1400W, 1600W|
|SF2400AC+|2026| <sup>(*1)|ja|nein|0| 800 W (Standard) / <br>2400 W <sup>(*Premium)| 2400Wh|kein||2400W|
|SF2400Pro|2026 |<sup>(*1)|ja|nein|5 <sup>(*4)| 800 W (Standard) / <br>2400 W <sup>(*Premium)| 2400Wh|4 MPPT|3000 W|2400W|

- (*1) Funktional kompatibel, jedoch abweichende Abmessungen (Nicht empfohlen von Zendure)
- (*Premium), anmeldepflichtig, Zitat Handbuch SF2400Pro: "Der Wechselrichter ist standardmäßig auf 800 W AC-Ausgangsleistung begrenzt. Wenn Sie diesen Wert erhöhen möchten, muss ein zugelassener Elektriker die Installation prüfen und die Einhaltung der geltenden Sicherheitsanforderungen bestätigen. Nach der Prüfung können Sie die Erhöhung auf 2400 W in der Zendure App beantragen."
- (*3) angeschlossene Panelleistung kann größer sein
- (*4) die Zahl gibt die Anzahl von Zusatzakkus an, zusätzlich zu dem bereits integrierten

---

|Akkutyp |Veröffentlicht|Kapazität (Wh)|Ladeleistung (W) |Entladeleistung (W)|Frosttauglich <br>(<0 Grad)|Bemerkung|
|---|---|---|---| ---|---|---|
|1000|2023|980| 800W Max|1200W Max| nein|
|2000|2023|1920| 1200W Max|1200W Max| ja|
|1000S|2024|1920| 960W Max|1200W Max| ja|
|2000S|2024|1920| 1200W Max|1200W Max| ja|
|3000X|2025|2880| 2880W Max| 2880W Max| ja|:bangbang: nur SF2400AC|
|2000X|2026|1920| 1680W Max| 1680W Max| ja|
|3000L|2026| 2880| 1680W Max| 1680W Max| ja|

- Im Verbund mehrerer Akkus sind am jeweiligen Hub auch höhere Entladeleistungen möglich.
- [Zendure Akkuserie, Datenblätter](https://github.com/surfer1264/ZendureWiki/wiki/Zendure-Akkuserie)
---

Feature | SolarFlow 2400 AC | SolarFlow 2400 AC+ (Neu)
-- | -- | --
PV-Eingänge | Keine | Keine
Max. AC-Ladeleistung | Bis 2400W (teils Software-limitiert) | Stabilere 2400W (optimierte Kühlung)
Konnektivität | WLAN / Bluetooth | Zusätzlicher RJ45 (kein Ethernet)
Batterie-Optionen | Fokus auf AB3000X | Optimiert für AB3000L (neue L-Serie)
Design / Form | Flach, eher für Regal/Boden | Kompakteres, teils vertikales "Stack-Design"
Notstrom (Off-Grid) | Ja  | Ja, Notstromfähig (*1)
Kühlung||das Kühlsystem deutlich verbessert durch Bauform

(*1) Bei Netzausfall schaltet das System innerhalb von 15 ms auf Batteriebetrieb um und versorgt die Last mit bis zu 2400 W max. (Zitat Handbuch aus SF2400Pro, im Handbuch des SF2400AC steht dieser Satz nicht)

---

## Links
|---|---|---|---| ---| ---|---| ---| ---|---|---|
|SF1200|2023|ja|<sup>(*1)|nein|4| 1200 W|nein| 2 MPTT| 1000W|nein|
|SF2000|2024|ja|<sup>(*1)|nein|4| 1200 W|nein| 2 MPTT| 1800W|nein|
|Hyper 2000|2024|ja|<sup>(*1)|nein|4| 1200 W|nein| 2 MPTT|1800W|nein |
|SF800|2025|ja|<sup>(*1)|nein|6| 800 W|nein|2 MPTT| 1200W|nein| 
|SF800Pro|2025|ja|<sup>(*1)|nein|5 <sup>(*4)| 800 W|1920Wh|4 MPTT|2640W|1000W| 
|SF800Plus|2025|ja|<sup>(*1)|nein|5 <sup>(*4)| 800 W | 1920Wh|2 MPTT|1500 W| nein|
|SF2400AC|2025|nein|nein|ja|0| 2400 W|2400Wh|kein||2400W|
|SF1600AC+|2026|ja|<sup>(*1)|nein|0| 800 W (Standard) / 1400W/1600W <sup>(*Premium) |1920Wh|kein|| 1400W, 1600W|
|SF2400AC+|2026| <sup>(*1)|ja|nein|0| 800 W (Standard) / <br>2400 W <sup>(*Premium)| 2400Wh|kein||2400W|
|SF2400Pro|2026 |<sup>(*1)|ja|nein|5 <sup>(*4)| 800 W (Standard) / <br>2400 W <sup>(*Premium)| 2400Wh|4 MPPT|3000 W|2400W|