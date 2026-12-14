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

## Aufgabe 8: Musiksammlung

Ein Titel hat genau 1 Gruppe und genau 1 Genre → beide Beziehungen **mc:1**

```mermaid
erDiagram
    Musikgruppe ||--o{ Musiktitel : "spielt"
    Musikgenre ||--o{ Musiktitel : "hat"
```

Musiktitel

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| ISRC | VarChar | X | | X | X |
| Name | VarChar | | | X | |
| Dauer (Sekunden) | Integer | | | X | |
| Favorit | Boolean | | | | |
| GruppeID | Integer | | X | X | |
| GenreID | Integer | | X | X | |

Musikgruppe

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| GruppeID | Integer | X | | X | X |
| Name | VarChar | | | X | |

Musikgenre

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| GenreID | Integer | X | | X | X |
| Name | VarChar | | | X | |

## Aufgabe 9: Ticketservice Fussballstadion

**Offene Fragen an Herrn Muster:** Braucht man an der Abendkasse ein Konto? Wie wird der Preis berechnet? Gilt die Saisonkarte für einen festen Platz?

Ein Spiel hat viele Plätze, ein Platz wird bei vielen Spielen verkauft → **mc:mc** → Zwischentabelle **Ticket**

```mermaid
erDiagram
    Kunde |o--o{ Ticket : "kauft"
    Spiel ||--o{ Ticket : "hat"
    Sitzplatz ||--o{ Ticket : "gehört zu"
    Mannschaft ||--o{ Spiel : "spielt"
```

Kunde

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| KundeID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Geburtsdatum | Date | | | X | |
| Städtisch | Boolean | | | X | |
| Gesperrt | Boolean | | | X | |

Sitzplatz

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SitzplatzID | Integer | X | | X | X |
| Sektor (A–D) | VarChar | | | X | |
| Reihe | Integer | | | X | |
| Nummer (1–500) | Integer | | | X | |

Spiel

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SpielID | Integer | X | | X | X |
| Datum | Date | | | X | |
| HeimteamID | Integer | | X | X | |
| GastteamID | Integer | | X | X | |

Mannschaft

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| MannschaftID | Integer | X | | X | X |
| Name | VarChar | | | X | |

Ticket

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| TicketID | Integer | X | | X | X |
| KundeID | Integer | | X | | |
| SpielID | Integer | | X | X | |
| SitzplatzID | Integer | | X | X | |
| Preis | Decimal | | | X | |
