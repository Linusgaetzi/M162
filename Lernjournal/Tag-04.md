# Tag 4 – Auswertungen mit Excel

## Auftrag 1: Exceltabelle

<img width="2876" height="1800" alt="image" src="https://github.com/user-attachments/assets/39be773c-9efd-4276-bcc1-0000f06b813f" />

## Auftrag 2: Notendurchschnitt

In A1 steht `Namen`, in B1 `Note`, darunter 10 Namen und 10 Noten. Der Durchschnitt in **B12**:

```
=MITTELWERT(B2:B11)
```

## Auftrag 3: Manipulation mit Diagrammen

| Fall | Was ist falsch? |
|---|---|
| 1 Umsatz | Die y-Achse beginnt bei 100 statt 0, kleine Unterschiede sehen gross aus. |
| 2 Umsatz mit Pfeil | Keine Werte auf der Achse, der Pfeil täuscht Wachstum vor. |
| 3 PW-Produktion | Die Jahre auf der x-Achse haben ungleiche Abstände. |
| 4 Staatsschulden USA | Logarithmische Achse lässt das Wachstum flach aussehen. |
| 5 Ponys | Bilder wachsen in Höhe und Breite, dadurch wirkt der Unterschied zu gross. |
| 6 Hausmüll | Keine Null auf der Achse, ein kleiner Rückgang sieht riesig aus. |
| 7 BILD Klinsmann | 3D-Kuchen verzerrt die Anteile, wichtige Werte werden weggelassen. |
| 8 Störche und Babys | Zwei Kurven sehen gleich aus, haben aber nichts miteinander zu tun. |

**Merke:** Achse bei 0 beginnen, Werte beschriften, kein 3D.

## Auftrag 4: Diagrammtypen

| Diagramm | Wofür? |
|---|---|
| Säulen / Balken | Werte vergleichen |
| Linie | Entwicklung über die Zeit |
| Kreis | Anteile von einem Ganzen |
| Punkt (XY) | Zusammenhang zwischen zwei Werten |
| Histogramm | Häufigkeit von Werten |

Ein Diagramm braucht: Titel, Achsentitel mit Einheit, Legende und wenn nötig eine Quelle.

**Diagramm in Excel erstellen:** Daten markieren → Einfügen → Diagramm wählen → mit dem **+** Titel und Beschriftungen hinzufügen.

Danach gab es diese Aufträge:
- **Parteizugehörigkeit** ([Auftrag_DiagrammeI](https://gitlab.com/ch-tbz-it/Stud/m162/-/blob/main/Auswertungen_Excel/Auftr%C3%A4ge/Auftrag_DiagrammeI.md))
- **Corona Situation** ([Auftrag_DiagrammeII](https://gitlab.com/ch-tbz-it/Stud/m162/-/blob/main/Auswertungen_Excel/Auftr%C3%A4ge/Auftrag_DiagrammeII.md))
- **Hans Rosling** (siehe Auftrag 5)

## Auftrag 5: Schwachstellen bei Hans Rosling

- Die x-Achse ist logarithmisch, das wird nicht erklärt.
- Es werden nur Durchschnitte pro Land gezeigt.
- Die alten Daten sind zum grossen Teil geschätzt.
- Die Animation ist schnell, man kann nichts selbst nachprüfen.

## Auftrag 6: Excel-Funktionen

| Funktion | Bedeutung |
|---|---|
| `=ANZAHL(Bereich)` | zählt Zellen mit Zahlen |
| `=MAX(Bereich)` | grösster Wert |
| `=MIN(Bereich)` | kleinster Wert |
| `=MITTELWERT(Bereich)` | Durchschnitt |
| `=ZÄHLENWENN(Bereich;"Wert")` | wie oft ein Wert vorkommt |
| `=WENN(Bedingung;Dann;Sonst)` | Wenn-dann-Abfrage |
| `=UND(a;b)` | wahr, wenn beide wahr sind |
| `=ODER(a;b)` | wahr, wenn mindestens eins wahr ist |

## Auftrag 7: Notenliste

Datei: [Notenliste.xlsx](Dateien/Notenliste.xlsx)

| Was | Formel |
|---|---|
| Notendurchschnitt | `=MITTELWERT(D3:F3)` |
| Zeugnisnote (auf 0.5 gerundet) | `=RUNDEN(G3*2;0)/2` |
| Bestanden | `=H3>=4` |
| Höchste Note | `=MAX(H3:H20)` |
| Tiefste Note | `=MIN(H3:H20)` |
| Anzahl pro Note | `=ZÄHLENWENN($H$3:$H$20;K10)` |

**Resultat:** Höchste Note 6.0, tiefste 4.0, Durchschnitt 4.7. Alle haben bestanden.

![Verteilung der Zeugnisnoten](Bilder/tag04-zeugnisnoten.png)
