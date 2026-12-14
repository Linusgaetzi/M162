# Tag 3 – Zeichenkodierung und Datenstrukturen

## Zeichenkodierung

Ein Computer speichert nur Zahlen. Darum braucht es eine Tabelle, die jedem Zeichen eine Zahl gibt.

| Kodierung | Grösse | Anzahl Zeichen | Bemerkung |
|---|---|---|---|
| ASCII | 7 Bit | 128 | nur Englisch, keine Umlaute |
| ANSI | 8 Bit | 256 | mit Umlauten, aber je nach Land anders |
| UTF-8 | 1–4 Byte | alle Zeichen | Standard im Web, kompatibel mit ASCII |
| UTF-16 | 2 oder 4 Byte | alle Zeichen | wird in Windows und Java verwendet |
| UTF-32 | 4 Byte | alle Zeichen | braucht viel Platz, selten |

**Unicode** ist ein Zeichensatz für alle Schriften der Welt. Jedes Zeichen hat eine Nummer, z. B. `U+0041` = A.
UTF-8, UTF-16 und UTF-32 sind verschiedene Arten, diese Nummern zu speichern.

**Zeichensalat:** Wird ein UTF-8-Text als ANSI gelesen, wird aus «ä» zum Beispiel «Ã¤».

## Datenstrukturen

| Datenstruktur | Prinzip | Beispiel |
|---|---|---|
| Hashmap | Schlüssel → Wert | Garderobe: Nummer 42 → Haken 42 |
| Binärer Suchbaum | links kleiner, rechts grösser | Zahlenraten mit «höher / tiefer» |
| Linked List | jedes Element zeigt auf das nächste | Schnitzeljagd |
| Stack (LIFO) | oben rein, oben raus | Tellerstapel, Ctrl+Z |
| Queue (FIFO) | hinten rein, vorne raus | Kassenschlange |
| Heap | grösster (oder kleinster) Wert ist immer oben | Chef steht oben |
| PriorityQueue | Wichtigstes kommt zuerst raus | Notaufnahme im Spital |

```
Stack:   [C] ← zuerst raus        Queue:   raus ← [A] [B] [C] ← rein
         [B]
         [A]
```
