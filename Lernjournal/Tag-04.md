# Tag 4

## Auftrag 1 Exceltabelle


<img width="2876" height="1800" alt="image" src="https://github.com/user-attachments/assets/39be773c-9efd-4276-bcc1-0000f06b813f" />

## Auftrag 2 Erste Schritte: Notendurchschnitt

In A1 steht `Namen`, in B1 `Note`, darunter 10 Namen (A2:A11) und 10 Noten (B2:B11).
Der Durchschnitt in **B12** wird automatisch berechnet mit:

```
=MITTELWERT(B2:B11)
```

## Auftrag 3 Manipulation mit Diagrammen erkennen

| Fall | Was wird verzerrt? | Wie? | Zweck |
|---|---|---|---|
| 1 Umsatz (100–105) | Grösse der Schwankungen | Die y-Achse beginnt bei 100 statt bei 0. Ein Unterschied von max. 5 % sieht riesig aus. | Wachstum dramatischer zeigen, als es ist |
| 2 Umsatz mit Pfeil | Trend | Keine Werte auf der y-Achse, nur ein günstiger Zeitraum gewählt, der Pfeil am Schluss suggeriert, dass es weiter steil nach oben geht. | Erfolg vortäuschen |
| 3 PW-Produktion GB | Steigung der Kurve | Die x-Achse ist ungleichmässig (1972–1980 = 8 Jahre, 1986–1987 = 1 Jahr, aber gleich breit). Zusätzlich beginnt die y-Achse bei 0.8. Die Autos lenken ab. | Einbruch dramatisch, Erholung stark aussehen lassen |
| 4 Staatsverschuldung USA | Wachstum | Logarithmische y-Achse: Exponentielles Wachstum sieht wie ein gleichmässiger, flacher Anstieg aus. Linear dargestellt explodiert die Kurve ab 1980. Keine Inflationsbereinigung. | Je nach Achse verharmlosen oder einzelnen Präsidenten die Schuld geben |
| 5 Verkaufte Ponys | Verhältnis der Werte | Die Werte werden mit Bildern dargestellt, die in Höhe **und** Breite wachsen. Die Fläche wächst dadurch viel stärker als die Verkaufszahl. | Verkaufserfolg übertreiben |
| 6 Hausmüll (Spiegel) | Rückgang | Die Skala hat keine Null und keine Achse. 443 → 425 kg (ca. 4 %) wird als steiler Absturz gezeichnet. | Beweisen, dass die Müllmenge «dramatisch» sinkt |
| 7 BILD Klinsmann | Anteile | 3D-Kuchen: vordere Stücke wirken grösser. Die Schlagzeile nennt nur 5 % «sehr zufrieden», verschweigt aber die 34 % «zufrieden». Die Werte ergeben zusammen nur 72 %. | Stimmung gegen Klinsmann machen |
| 8 Störche und Babys | Zusammenhang | Zwei verschiedene y-Achsen werden so skaliert, dass die Kurven parallel laufen. Korrelation ist aber keine Kausalität. | Scheinzusammenhang zeigen |

**Fazit:** Achse bei 0 beginnen, gleichmässige Achseneinteilung, Werte beschriften, kein 3D, keine Bildsymbole mit Fläche, Quelle angeben.

## Auftrag 4 Theorie: Diagrammtypen und Diagramme erstellen

| Diagrammtyp | Wofür? |
|---|---|
| Säulen / Balken | Werte von Kategorien vergleichen |
| Gestapelte Säulen | Zusammensetzung **und** Total vergleichen (z. B. Geburten männlich/weiblich) |
| Linie | Entwicklung über die Zeit |
| Kreis (2D) | Anteile eines Ganzen (100 %), nur wenige Kategorien |
| Ring | wie Kreis, mehrere Reihen möglich |
| Fläche | Entwicklung und Menge über die Zeit |
| Punkt (XY) | Zusammenhang zwischen zwei Zahlenwerten |
| Netz | mehrere Merkmale einer Sache vergleichen (z. B. Lehrerbewertung) |
| Kurs | Min, Max und Schlusskurs (Aktien) |
| Verbund | zwei Datenreihen mit verschiedenen Einheiten kombinieren |
| Histogramm | Häufigkeit von Werten (z. B. Noten) |

**Diagramm richtig beschriften:** Diagrammtitel, Achsentitel, Grössenachse (y) mit Einheit, Rubrikenachse (x) mit Einheit, Gitternetz, Legende (Datenreihe), wenn nötig Datenbeschriftung und Quelle.

**Diagramm erstellen in Excel:** Daten inkl. Überschriften markieren → *Einfügen* → *Diagramme* → Typ wählen → mit dem **+** (Diagrammelemente) Titel, Achsentitel, Legende und Datenbeschriftungen ergänzen → bei Bedarf *Daten auswählen* oder *Diagrammtyp ändern*.

### Aufträge zu den Diagrammen

Nach der Theorie gab es eine Lehrerdemo zur Erstellung von Excel-Diagrammen. Danach folgten diese Aufträge:

- **Parteizugehörigkeit:** Diagramm-Auftrag in Excel ([Auftrag_DiagrammeI](https://gitlab.com/ch-tbz-it/Stud/m162/-/blob/main/Auswertungen_Excel/Auftr%C3%A4ge/Auftrag_DiagrammeI.md))
- **Corona Situation:** Diagramm-Auftrag in Excel ([Auftrag_DiagrammeII](https://gitlab.com/ch-tbz-it/Stud/m162/-/blob/main/Auswertungen_Excel/Auftr%C3%A4ge/Auftrag_DiagrammeII.md))
- **Hans Rosling's The Joy of Stats:** Schwachstellen der Präsentation finden (siehe Auftrag 5)
- **Konsumentenpreise** (für Lernturbos): Diagramm-Auftrag in Excel ([Auftrag_Konsumentenpreise](https://gitlab.com/ch-tbz-it/Stud/m162/-/blob/main/Auswertungen_Excel/Auftr%C3%A4ge/Auftrag_Konsumentenpreise.md))

## Auftrag 5 Schwachstellen in «Hans Rosling's 200 Countries, 200 Years» (The Joy of Stats)

- Die x-Achse (Einkommen pro Person) ist **logarithmisch**, was nicht erklärt wird. Die Abstände zwischen armen und reichen Ländern wirken kleiner, als sie sind.
- Es werden **Durchschnittswerte pro Land** gezeigt. Unterschiede innerhalb eines Landes (arm/reich, Stadt/Land) sieht man nicht.
- Die Daten aus dem 19. Jahrhundert sind grösstenteils **geschätzt**. Die Unsicherheit wird nicht angezeigt.
- Die **Blasengrösse** (Bevölkerung) ist als Fläche schwer zu vergleichen, und kleine Länder gehen unter.
- Die Animation ist schnell und Rosling lenkt mit seiner Erzählung, wohin man schaut. Man kann nicht selbst nachprüfen.
- Es wird ein Zusammenhang zwischen Einkommen und Lebenserwartung suggeriert. **Korrelation ist aber nicht Kausalität.**

## Auftrag 6 Excel-Funktionen

| Funktion | Bedeutung | Würfelbeispiel (6,1,3,3,5,6,1,2,1,2,5,6,4,1,3) |
|---|---|---|
| `=ANZAHL(Bereich)` | zählt Zellen mit Zahlen | 15 |
| `=ANZAHL2(Bereich)` | zählt nicht leere Zellen | 15 |
| `=MAX(Bereich)` | grösster Wert | 6 |
| `=KGRÖSSTE(Bereich;k)` | k-grösster Wert, z. B. k=3 | 6 |
| `=MIN(Bereich)` | kleinster Wert | 1 |
| `=ZÄHLENWENN(Bereich;"Wert")` | Häufigkeit eines Werts | Wert 1 → 4 |
| `=HÄUFIGKEIT(Daten;Klassen)` | Häufigkeiten für alle Klassen auf einmal | 4, 2, 3, 1, 2, 3 |
| `=MITTELWERT(Bereich)` | Summe ÷ Anzahl | 49 ÷ 15 = 3.27 |
| `=WENN(Bedingung;Dann;Sonst)` | Selektion | |
| `=UND(a;b)` | nur wahr, wenn **beide** wahr sind | |
| `=ODER(a;b)` | wahr, wenn **mindestens einer** wahr ist | |

| a | b | UND | ODER |
|---|---|---|---|
| falsch | falsch | falsch | falsch |
| falsch | wahr | falsch | wahr |
| wahr | falsch | falsch | wahr |
| wahr | wahr | wahr | wahr |

Beispiel aus den Folien: `=WENN(UND(B2>8;C2>1);"Ja";"NEIN")`, `=ZÄHLENWENN(A2:A20;"<0")`, `=ANZAHL(A2:A20)`.
Hinweis: Für «minimal 8 Resultate» müsste es eigentlich `B2>=8` heissen.

## Auftrag 7 Notenliste

Datei: [Notenliste.xlsx](Dateien/Notenliste.xlsx)

| Was | Formel (Zeile 3, nach unten kopiert) |
|---|---|
| Notendurchschnitt (G) | `=MITTELWERT(D3:F3)` |
| Zeugnisnote auf 0.5 gerundet (H) | `=RUNDEN(G3*2;0)/2` |
| Bestanden (I, Boolean) | `=H3>=4` → WAHR / FALSCH |
| Höchste Zeugnisnote | `=MAX(H3:H20)` |
| Tiefste Zeugnisnote | `=MIN(H3:H20)` |
| Ø Zeugnisnote auf 1/10 | `=RUNDEN(MITTELWERT(H3:H20);1)` |
| Anzahl pro Note (Diagramm) | `=ZÄHLENWENN($H$3:$H$20;K10)` |

**Resultate:** Höchste Zeugnisnote 6.0, tiefste 4.0, Ø 4.7. Alle 18 Lernenden haben bestanden.

![Verteilung der Zeugnisnoten](Bilder/tag04-zeugnisnoten.png)

**Gauss'sche Glockenkurve?** Nur ansatzweise. Die meisten Noten liegen bei 4.5 und es gibt ein paar höhere Noten. Unter 4.0 hat es aber keine Note, die Verteilung ist also nicht symmetrisch. Für eine echte Glockenkurve sind 18 Lernende auch zu wenig.
