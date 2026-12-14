# Tag 5 – Entity-Relationship (ERM / ERD)

## Zusammenfassung

Eine relationale Datenbank soll Daten ohne Widersprüche und ohne doppelte Einträge (Redundanz) speichern.

**Begriffe**

| Begriff | Bedeutung | Beispiel |
|---|---|---|
| Entität | Tabelle | Personen |
| Attribut | Spalte | Kanton |
| Tupel / Datensatz | eine Zeile | 4, Egger, Anna, 2003, … |
| Attributwert | ein Wert in einer Zelle | Jona |
| Primärschlüssel (PK) | macht jede Zeile eindeutig | P-Nr. |
| Fremdschlüssel (FK) | verweist auf den PK einer anderen Tabelle | PLZ in Personen |
| Domäne | Datentyp | VarChar, Integer |

**Kardinalitäten**

| Zeichen | Bedeutung |
|---|---|
| 1 | genau eins |
| c | keins oder eins |
| m | eins oder mehrere |
| mc | keins, eins oder mehrere |

**Beziehungstypen**
- **Hierarchisch:** 1:c, 1:m, 1:mc
- **Konditionell:** c:c, c:m, c:mc
- **Netzwerkförmig:** m:m, m:mc, mc:mc → braucht eine **Zwischentabelle**

**ERM** zeigt die Beziehungen noch ohne Zwischentabellen. Im **ERD** sind die netzwerkförmigen Beziehungen mit Zwischentabellen aufgelöst.

---

## Aufgabe 1: Fragen zur Tabelle Personen

| Nr. | Frage | Antwort |
|---|---|---|
| 1 | «Personen» | Entität |
| 2 | «Kanton» | Attribut |
| 3 | «Jona» | Attributwert |
| 4 | ganze Zeile von Anna Egger | Tupel (Datensatz) |
| 5 | Primärschlüssel dieser Zeile | P-Nr. = 4 |
| 6 | Domäne von «Vorname» | VarChar |
| 7 | Domäne von «Jahrgang» | Integer |
| 8 | Domäne von «P-Nr.» | Integer |

## Aufgabe 2: Probleme in der Tabelle

- Die P-Nr. 2 kommt doppelt vor, darum ist sie kein richtiger Primärschlüssel.
- Susi Meier steht zweimal mit verschiedenen Wohnorten drin → Widerspruch (Inkonsistenz).
- Löscht man Anna Egger, ist auch der Ort Jona weg.
- Ort und Kanton werden bei jeder Person wiederholt (Redundanz).
- Norbert Notter hat zwei Orte in einem Feld.

**Lösung:** Die Tabelle wird in **Personen** und **Wohnort** aufgeteilt.

## Aufgabe 3: Personen – Wohnort

Eine Person hat genau einen Wohnort, an einem Ort wohnen mehrere Personen → **mc:1**

```mermaid
erDiagram
    Wohnort ||--o{ Personen : "hat"
```

Wenn eine Person mehrere Wohnorte haben kann (Norbert Notter), wird es netzwerkförmig. Dann braucht es die Zwischentabelle **PersonOrt**:

```mermaid
erDiagram
    Personen ||--|{ PersonOrt : "hat"
    Wohnort ||--o{ PersonOrt : "hat"
```

Personen

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| P-Nr. | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Vorname | VarChar | | | X | |
| Jahrgang | Integer | | | X | |

PersonOrt

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| P-Nr. | Integer | X | X | X | |
| PLZ | Integer | X | X | X | |

Wohnort

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| PLZ | Integer | X | | X | X |
| Ort | VarChar | | | X | |
| Kanton | VarChar | | | X | |

## Aufgabe 4: Kardinalitäten

| Nr. | Beziehung | Kardinalität | Typ |
|---|---|---|---|
| 1 | Mutter : Kind | 1 : m | hierarchisch |
| 2 | CH-Frau : CH-Mann (Ehe) | c : c | konditionell |
| 3 | Dozent : Lernender | m : m | netzwerkförmig |
| 4 | Bundesrat : Partei | mc : 1 | hierarchisch |
| 5 | Arzt : Fachgebiet | mc : m | netzwerkförmig |
| 6 | Person : Personalnummer | 1 : 1 | in eine Tabelle zusammenfassen |
| 7 | Fussballpartie : Schiedsrichter | mc : m | netzwerkförmig |
| 8 | Person : Telefonnummer | m : mc | netzwerkförmig |
| 9 | Fahrer : Fahrzeug | mc : m | netzwerkförmig |
| 10 | CH-Bürger : CH-Pass | 1 : c | hierarchisch |

## Aufgabe 5: Zwischentabellen

| Beziehung | Zwischentabelle |
|---|---|
| Dozent – Lernender | DozentLernender |
| Arzt – Fachgebiet | ArztFachgebiet |
| Fussballpartie – Schiedsrichter | PartieSchiedsrichter |
| Person – Telefonnummer | PersonTelefon |
| Fahrer – Fahrzeug | FahrerFahrzeug |

Beispiel Dozent – Lernender:

```mermaid
erDiagram
    Dozent ||--|{ DozentLernender : "unterrichtet"
    Lernender ||--|{ DozentLernender : "besucht"
```

Die Zwischentabelle enthält nur die beiden Fremdschlüssel (DozentID, LernenderID). Zusammen sind sie der Primärschlüssel.

## Aufgabe 6: Weitere Beispiele

| Beziehung | Kardinalität | Zwischentabelle |
|---|---|---|
| Film – Schauspieler | m : mc | FilmSchauspieler |
| Bestellung – Artikel | mc : m | BestellungArtikel (mit Menge) |
| Playlist – Song | mc : mc | PlaylistSong |

```mermaid
erDiagram
    Film ||--o{ FilmSchauspieler : "hat"
    Schauspieler ||--|{ FilmSchauspieler : "spielt in"
```

## Aufgabe 7: Buch – Autor

Ein Buch hat genau einen Autor, ein Autor schreibt mehrere Bücher → **mc:1**

```mermaid
erDiagram
    Autor ||--o{ Buch : "schreibt"
```

Autor

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| AutorID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Vorname | VarChar | | | X | |
| Geburtsdatum | Date | | | | |
| Nationalität | VarChar | | | | |

Buch

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| BuchID | Integer | X | | X | X |
| ISBN | VarChar | | | X | X |
| Titel | VarChar | | | X | |
| Erscheinungsjahr | Integer | | | | |
| AutorID | Integer | | X | X | |
