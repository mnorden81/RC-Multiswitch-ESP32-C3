# RC-Multiswitch-ESP32-C3 (v0.3, Entwurf)
Ein Multiswitch nach CRSF Multiswitch THT v1.1, TBD62083APG (NEG) bzw. TBD62783APG (POS), 8 Kanaele.

- Last: 5-12V (VLOAD, JST PH 2 an CN2 - Achtung: max. ca. 2A je Kontakt; TVS P6KE18A), max. 500mA je Kanal.
- R9-R16 (THT 1/4W) zwischen Treiber-Ausgang und Stiftleiste J1: kein Wert vorgegeben, der Anwender legt sie je Verbraucher aus, Leistung beachten. Zuordnung: R9 = Ausgang 1 ... R16 = Ausgang 8 (seit 2026-12-04, vorher umgekehrt).
- R1-R8 (Wert vom Anwender, Empfehlung auf der Platine) + LED1-8 (3mm): Kontroll-LED je Kanal, vom Steuersignal Sn gegen GND.
- Keine Pulldowns, keine Widerstaende in den UART-Leitungen.
- ESP32 wird aus +5V von CN1 (BEC/Empfaenger) versorgt.
- S0..S7 = IO0..IO7; UART A (Eingang): RX=IO20, TX=IO21; UART B (zusaetzlich): TX=IO10, RX=IO8. Adresse per Firmware/Web-UI/Lua.
- UART-Buchsen CN1, J5 (und J6 beim S3) als JST PH 4 horizontal (S4B-PH-K, bedrahtet). CN1 (UART A): 1 GND, 2 +5V, 3 RX, 4 TX. J5 (UART B): 1 GND, 2 +5V, 3 TX, 4 RX (1:1-Kabel zum naechsten Modul).

Zu pruefen: Pad-Namen am realen Board, Treiber-Erwaermung bei mehreren Kanaelen mit 500mA. NEG-Platine am 12.12.2026 aufgebaut und erfolgreich getestet. ERC/DRC in KiCad noch ausfuehren, Gerber vor einer neuen Bestellung neu exportieren.

## Board: ESP32-C3 SuperMini (v0.3)
- Symbol-Pads = Pad-Nummern des Boards laut mrtnvgr/KiCad_ESP32-C3-SuperMini (rechte Reihe 1..8 von unten: IO0-IO4, 3V3, GND, 5V; linke Reihe 9..16 von oben: IO5-IO10, IO20, IO21).
- Footprint `footprints.pretty/ESP32-C3-SuperMini_THT` (eigene Zeichnung, 2x8, Raster 2,54 mm, Reihenabstand 15,24 mm, USB oben). Bindung per `fp-lib-table` im Projekt. Vor dem Layout 1:1 am echten Board pruefen.
- IO8 haengt beim SuperMini an der Onboard-LED, IO9 am BOOT-Taster (UART B RX = IO8 beachten).

## Varianten negativ / positiv schaltend (Stand 2026-10-30)
Im Ordner `hardware` liegen zwei KiCad-Projekte (das fruehere Original-Projekt ist entfernt, es war elektrisch gleich mit NEG):
- `RC-Multiswitch-ESP32-C3-NEG`: negativ schaltend mit TBD62083APG (DMOS-Senkentreiber, Nachfolger des ULN2803A, gleiche Pinbelegung: Pin 9 GND, Pin 10 COM). Ein ULN2803A passt weiterhin in den Sockel. Verbraucher zwischen VLOAD (J1 gerade Pins, "+") und OUTn.
  - Spannungsabfall am Ausgang ca. 0,2-0,4 V statt ca. 1 V beim ULN2803A, dadurch deutlich weniger Waerme. Max. 500 mA je Kanal, Summe aller Kanaele max. ca. 1,5 A.
- `RC-Multiswitch-ESP32-C3-POS`: positiv schaltend mit TBD62783APG (DMOS-Quellentreiber, pinkompatibel zu UDN2981). Verbraucher zwischen OUTn (J1 ungerade Pins, "+") und GND (J1 gerade Pins, "-").
  - U2 Pin 9 = VCC an VLOAD, Pin 10 = GND (genau umgekehrt wie beim TBD62083APG/ULN2803A). NICHT mit ULN2803A oder TBD62083APG bestuecken.
  - Spannungsabfall am Ausgang nur ca. 0,2-0,5 V, daher auch mit VLOAD 5 V brauchbar. Max. 500 mA je Kanal, Summe aller Kanaele max. ca. 1,5 A.
  - Gegenueber NEG geaendert: Netze an U2 Pin 9/10 und an der J1-Schiene, drei Leiterbahnen an U2, Bestueckungsdruck an U2 und J1.
- Werte aus dem Datenblatt-Gedaechtnis, vor der Bestellung in den Datenblaettern von TBD62083APG und TBD62783APG pruefen. Noch nicht hardwaregetestet.
