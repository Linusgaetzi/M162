# Tag 5 – Entity-Relationship (ERM / ERD)

## Zusammenfassung

**Erwartungen an eine relationale Datenbank:** einfacher Datenzugriff, Flexibilität, Datenschutz (Zugriffsrechte), Datensicherheit (Schutz vor Verlust), Datenkonsistenz (keine Widersprüche), Redundanzfreiheit (nichts doppelt) und datenunabhängige Apps.

**Begriffe**

| Begriff | Bedeutung | Beispiel (Tabelle Personen) |
|---|---|---|
| Entität | Tabelle / Objekt | Personen |
| Attribut | Spalte / Eigenschaft | Kanton |
| Tupel / Datensatz | ganze Zeile | 4, Egger, Anna, 2003, 8645, Jona, St. Gallen |
| Attributwert | einzelner Wert in einer Zelle | Jona |
| Primärschlüssel (PK) | eindeutige Identifikation einer Zeile | P-Nr. |
| Fremdschlüssel (FK) | verweist auf den PK einer anderen Tabelle | PLZ in Personen |
| Domäne | erlaubter Wertebereich / Datentyp | VarChar, Integer |

**Kardinalitäten (Zehnder- und Krähenfussnotation)**

| Zehnder | Bedeutung | Krähenfuss |
|---|---|---|
| 1 | genau eine Entsprechung | `\|\|` |
| c | keine oder genau eine | `o\|` |
| m | eine oder mehrere | `\|<` |
| mc | keine, eine oder mehrere | `o<` |

Die Kardinalität steht jeweils **bei der Entität, die gezählt wird**. Beispiel `Mutter 1 ──── m Kind`: Ein Kind hat genau **1** Mutter, eine Mutter hat **m** Kinder.

**Beziehungstypen**

| Typ | Kombinationen |
|---|---|
| Hierarchisch | 1:c, 1:m, 1:mc (und umgekehrt) |
| Konditionell | c:c, c:m, c:mc (und umgekehrt) |
| Netzwerkförmig | m:m, m:mc, mc:mc (und umgekehrt) |

1:1 ist in M162 kein Thema: Solche Entitäten kann man zu einer zusammenfassen.

**ERM oder ERD?**
- **ERM** (ER-Modell): konzeptionelle Beschreibung von Entitäten, Attributen und Beziehungen. Netzwerkförmige Beziehungen sind **noch nicht aufgelöst**.
- **ERD** (ER-Diagramm): grafische Darstellung. Netzwerkförmige Beziehungen sind **mit Zwischentabellen aufgelöst**.

**Zwischentabelle:** Eine netzwerkförmige Beziehung kann man in einer relationalen DB nicht direkt umsetzen. Man macht daraus eine Zwischentabelle, deren Primärschlüssel aus den beiden Fremdschlüsseln zusammengesetzt ist.
Regel: `A X ──── Y B` wird zu `A 1 ──── Y AB X ──── 1 B`

**Tabellenbeschreibung:** pro Attribut die Domäne, PK, FK, NOT NULL (darf nicht leer sein) und UNIQUE (darf nur einmal vorkommen).

---

## Aufgabe 1: Fragen zur Tabelle Personen

| Nr. | Frage | Antwort |
|---|---|---|
| 1 | «Personen» | Entität |
| 2 | «Kanton» | Attribut |
| 3 | «Jona» | Attributwert |
| 4 | Zeile «4 Egger Anna 2003 8645 Jona St. Gallen» | Tupel (Datensatz) |
| 5 | Primärschlüssel dieser Zeile | P-Nr. = 4 |
| 6 | Domäne von «Vorname» (z. B. Susi) | Text: String / VarChar |
| 7 | Domäne von «Jahrgang» (z. B. 2004) | Ganzzahl: Integer (4-stellig) |
| 8 | Domäne von «P-Nr.» (z. B. 4) | Ganzzahl: Integer (positiv, eindeutig) |

## Aufgabe 2: Probleme mit Redundanz und Inkonsistenz

- **Einfüge-Anomalie:** Die P-Nr. 2 kommt doppelt vor. Darum kann P-Nr. kein Primärschlüssel sein, und ohne eindeutigen Schlüssel lassen sich neue Einträge nicht sauber erfassen.
- **Änderungs-Anomalie:** Susi Meier steht zweimal mit verschiedenen Wohnorten in der Tabelle. Das ist ein Widerspruch (Inkonsistenz), weil eine Änderung nur an einer Stelle gemacht wurde.
- **Lösch-Anomalie:** Löscht man Anna Egger, verschwindet auch der Ort Jona aus der Tabelle.
- **Redundanz:** Ort und Kanton werden bei jeder Person wiederholt (z. B. 8050 Oerlikon Zürich).
- **Unklare Domäne:** Norbert Notter hat zwei PLZ und zwei Orte in einem Feld.

**Verbesserung:** Die Tabelle wird in **Personen** und **Wohnort** aufgeteilt. In Personen bleibt nur die PLZ als Fremdschlüssel.

## Aufgabe 3: Beziehungstyp Personen – Wohnort

Eine Person hat genau einen Wohnort, an einem Wohnort wohnen keine, eine oder mehrere Personen → **mc:1** (hierarchisch).

```
Personen  mc ──────── 1  Wohnort
```

```mermaid
erDiagram
    Wohnort ||--o{ Personen : "ist Wohnort von"
    Personen {
        int PNr PK
        varchar Name
        varchar Vorname
        int Jahrgang
        int PLZ FK
    }
    Wohnort {
        int PLZ PK
        varchar Ort
        varchar Kanton
    }
```

**Norbert Notter mit zwei Wohnorten:** Jetzt kann eine Person mehrere Wohnorte haben → `Personen mc ──── m Wohnort` (netzwerkförmig). Lösung mit der Zwischentabelle **PersonOrt**:

```
Personen  1 ──── m  PersonOrt  mc ──── 1  Wohnort
```

```mermaid
erDiagram
    Personen ||--|{ PersonOrt : "wohnt"
    Wohnort ||--o{ PersonOrt : "ist Wohnort von"
    Personen {
        int PNr PK
        varchar Name
        varchar Vorname
        int Jahrgang
    }
    PersonOrt {
        int PNr PK, FK
        int PLZ PK, FK
    }
    Wohnort {
        int PLZ PK
        varchar Ort
        varchar Kanton
    }
```

**Tabellenbeschreibungen**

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
| P-Nr. | Integer | X | X | X | (X)* |
| PLZ | Integer | X | X | X | (X)* |

\* Der PK ist die Kombination aus beiden Fremdschlüsseln. Nur P-Nr. **und** PLZ zusammen müssen UNIQUE sein.

Wohnort

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| PLZ | Integer | X | | X | X |
| Ort | VarChar | | | X | |
| Kanton | VarChar | | | X | |

Bemerkung: In der Realität ist die PLZ nicht immer eindeutig (mehrere Orte können dieselbe PLZ haben). In einer echten DB wäre eine eigene Ort-ID sicherer.

## Aufgabe 4: Kardinalitäten der 10 Beziehungen

| Nr. | Beziehung | Annahme / Umschreibung | Kardinalität | Typ |
|---|---|---|---|---|
| 1 | Mutter:Kind | Leibliche Mutter. Eine Mutter hat 1 oder mehrere Kinder, ein Kind hat genau 1 Mutter. | 1:m | hierarchisch |
| 2 | CH-Frau:CH-Mann | Aktuelle Ehe. Jede Person ist mit höchstens 1 Person verheiratet. | c:c | konditionell |
| 3 | Dozent:Lernender | Ein Dozent hat mehrere Lernende, ein Lernender hat mehrere Dozenten. | m:m | netzwerkförmig |
| 4 | CH-Bundesrat:CH-Partei | Ein Bundesrat gehört genau 1 Partei an, eine Partei stellt 0 bis mehrere Bundesräte. | mc:1 | hierarchisch |
| 5 | Arzt:Fachgebiet | Ein Arzt hat 1 oder mehrere Fachgebiete, ein Fachgebiet hat 0 bis viele Ärzte. | mc:m | netzwerkförmig |
| 6 | Person:Personalnummer | In einer Firma hat jede Person genau 1 Nummer und jede Nummer gehört genau 1 Person. | 1:1 | → zusammenfassen (Personalnummer als Attribut von Person) |
| 7 | Fussballpartie:Schiedsrichter | Schiedsrichter-Team (Haupt-, Assistenzschiedsrichter). Ein Schiri pfeift 0 bis viele Partien. | mc:m | netzwerkförmig |
| 8 | Person:Telefonnummer | Eine Person hat 0 bis viele Nummern, eine Festnetznummer nutzen 1 oder mehrere Personen. | m:mc | netzwerkförmig |
| 9 | Fahrer:Fahrzeug | Firmenflotte. Ein Fahrer fährt 1 oder mehrere Fahrzeuge, ein Fahrzeug hat 0 bis viele Fahrer. | mc:m | netzwerkförmig |
| 10 | CH-Bürger:CH-Pass | Gültiger Pass. Ein Bürger hat keinen oder 1 Pass, ein Pass gehört genau 1 Bürger. | 1:c | hierarchisch |

Hinweis: Die Kardinalität hängt von der Annahme ab. Speichert man z. B. alle Ehen über die Zeit, wird CH-Frau:CH-Mann zu mc:mc. Pfeift nur ein Hauptschiedsrichter, wird Fussballpartie:Schiedsrichter zu mc:1.

## Aufgabe 5: Netzwerkförmige Beziehungen mit Zwischentabellen

Netzwerkförmig sind: **Dozent:Lernender, Arzt:Fachgebiet, Fussballpartie:Schiedsrichter, Person:Telefonnummer, Fahrer:Fahrzeug**.

| ERM (nicht aufgelöst) | ERD (mit Zwischentabelle) |
|---|---|
| `Dozent m ── m Lernender` | `Dozent 1 ── m DozentLernender m ── 1 Lernender` |
| `Arzt mc ── m Fachgebiet` | `Arzt 1 ── m ArztFachgebiet mc ── 1 Fachgebiet` |
| `Fussballpartie mc ── m Schiedsrichter` | `Fussballpartie 1 ── m FussballpartieSchiedsrichter mc ── 1 Schiedsrichter` |
| `Person m ── mc Telefonnummer` | `Person 1 ── mc PersonTelefonnummer m ── 1 Telefonnummer` |
| `Fahrer mc ── m Fahrzeug` | `Fahrer 1 ── m FahrerFahrzeug mc ── 1 Fahrzeug` |

### Dozent – Lernender

```mermaid
erDiagram
    Dozent ||--|{ DozentLernender : "unterrichtet"
    Lernender ||--|{ DozentLernender : "besucht"
    Dozent {
        int DozentID PK
        varchar Name
    }
    DozentLernender {
        int DozentID PK, FK
        int LernenderID PK, FK
    }
    Lernender {
        int LernenderID PK
        varchar Name
    }
```

### Arzt – Fachgebiet

```mermaid
erDiagram
    Arzt ||--|{ ArztFachgebiet : "hat"
    Fachgebiet ||--o{ ArztFachgebiet : "gehört zu"
    Arzt {
        int ArztID PK
        varchar Name
    }
    ArztFachgebiet {
        int ArztID PK, FK
        int FachgebietID PK, FK
    }
    Fachgebiet {
        int FachgebietID PK
        varchar Bezeichnung
    }
```

### Fussballpartie – Schiedsrichter

```mermaid
erDiagram
    Fussballpartie ||--|{ FussballpartieSchiedsrichter : "hat"
    Schiedsrichter ||--o{ FussballpartieSchiedsrichter : "pfeift"
    Fussballpartie {
        int PartieID PK
        date Datum
    }
    FussballpartieSchiedsrichter {
        int PartieID PK, FK
        int SchiedsrichterID PK, FK
        varchar Rolle "Haupt- oder Assistenzschiedsrichter"
    }
    Schiedsrichter {
        int SchiedsrichterID PK
        varchar Name
    }
```

### Person – Telefonnummer

```mermaid
erDiagram
    Person ||--o{ PersonTelefonnummer : "hat"
    Telefonnummer ||--|{ PersonTelefonnummer : "gehört zu"
    Person {
        int PersonID PK
        varchar Name
    }
    PersonTelefonnummer {
        int PersonID PK, FK
        int TelefonID PK, FK
    }
    Telefonnummer {
        int TelefonID PK
        varchar Nummer
    }
```

### Fahrer – Fahrzeug

```mermaid
erDiagram
    Fahrer ||--|{ FahrerFahrzeug : "fährt"
    Fahrzeug ||--o{ FahrerFahrzeug : "wird gefahren von"
    Fahrer {
        int FahrerID PK
        varchar Name
    }
    FahrerFahrzeug {
        int FahrerID PK, FK
        int FahrzeugID PK, FK
    }
    Fahrzeug {
        int FahrzeugID PK
        varchar Kennzeichen
    }
```

## Aufgabe 6: Weitere netzwerkförmige Beziehungen (ERM und ERD)

### Film – Schauspieler (m:mc)

Ein Film hat 0 bis viele Schauspieler (z. B. Animationsfilm), ein Schauspieler hat in 1 oder mehreren Filmen gespielt.

ERM:

```mermaid
erDiagram
    Film }|--o{ Schauspieler : "spielt in"
```

ERD: `Film 1 ── mc FilmSchauspieler m ── 1 Schauspieler`

```mermaid
erDiagram
    Film ||--o{ FilmSchauspieler : "hat"
    Schauspieler ||--|{ FilmSchauspieler : "spielt in"
    Film {
        int FilmID PK
        varchar Titel
        int Erscheinungsjahr
    }
    FilmSchauspieler {
        int FilmID PK, FK
        int SchauspielerID PK, FK
        varchar Rolle
    }
    Schauspieler {
        int SchauspielerID PK
        varchar Vorname
        varchar Nachname
    }
```

### Bestellung – Artikel (mc:m)

Eine Bestellung enthält 1 oder mehrere Artikel, ein Artikel kommt in 0 bis vielen Bestellungen vor.

ERM:

```mermaid
erDiagram
    Bestellung }o--|{ Artikel : "enthält"
```

ERD: `Bestellung 1 ── m BestellungArtikel mc ── 1 Artikel`

```mermaid
erDiagram
    Bestellung ||--|{ BestellungArtikel : "enthält"
    Artikel ||--o{ BestellungArtikel : "kommt vor in"
    Bestellung {
        int BestellungID PK
        date Bestelldatum
    }
    BestellungArtikel {
        int BestellungID PK, FK
        int ArtikelID PK, FK
        int Menge
        decimal Einzelpreis
    }
    Artikel {
        int ArtikelID PK
        varchar Bezeichnung
        decimal Preis
    }
```

### Playlist – Song (mc:mc)

Eine Playlist kann leer sein oder viele Songs enthalten, ein Song kann in keiner oder vielen Playlists sein.

ERM:

```mermaid
erDiagram
    Playlist }o--o{ Song : "enthält"
```

ERD: `Playlist 1 ── mc PlaylistSong mc ── 1 Song`

```mermaid
erDiagram
    Playlist ||--o{ PlaylistSong : "enthält"
    Song ||--o{ PlaylistSong : "ist in"
    Playlist {
        int PlaylistID PK
        varchar Name
    }
    PlaylistSong {
        int PlaylistID PK, FK
        int SongID PK, FK
        int Position
    }
    Song {
        int SongID PK
        varchar Titel
        int Dauer "Sekunden"
    }
```

## Aufgabe 7: Buch – Autor (mc:1)

Ein Buch hat genau einen Autor, ein Autor hat keine, eines oder mehrere Bücher geschrieben.

```mermaid
erDiagram
    Autor ||--o{ Buch : "schreibt"
    Buch {
        int BuchID PK
        varchar ISBN
        varchar Titel
        int Erscheinungsjahr
        int Seitenzahl
        int AutorID FK
    }
    Autor {
        int AutorID PK
        varchar Vorname
        varchar Nachname
        date Geburtsdatum
        varchar Nationalitaet
    }
```

Buch

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| BuchID | Integer | X | | X | X |
| ISBN | VarChar | | | X | X |
| Titel | VarChar | | | X | |
| Erscheinungsjahr | Integer | | | | |
| Seitenzahl | Integer | | | | |
| AutorID | Integer | | X | X | |

Autor

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| AutorID | Integer | X | | X | X |
| Vorname | VarChar | | | X | |
| Nachname | VarChar | | | X | |
| Geburtsdatum | Date | | | | |
| Nationalität | VarChar | | | | |

## Aufgabe 8: Musiksammlung

**Entitäten:** Musiktitel, Musikgruppe, Musikgenre

**Schlüssel:** Der ISRC-Code ist eindeutig und käme als natürlicher Schlüssel in Frage. Ich verwende trotzdem eine künstliche ID (kurz, ändert sich nie) und setze ISRC auf UNIQUE.

**Beziehungen**
- Ein Musiktitel wird von genau 1 Musikgruppe gespielt, eine Gruppe hat 0 bis viele Titel → Musiktitel:Musikgruppe = **mc:1**
- Ein Musiktitel gehört zu genau 1 Genre, ein Genre hat 0 bis viele Titel → Musiktitel:Musikgenre = **mc:1**

```
Musikgruppe  1 ──── mc  Musiktitel  mc ──── 1  Musikgenre
```

```mermaid
erDiagram
    Musikgruppe ||--o{ Musiktitel : "spielt"
    Musikgenre ||--o{ Musiktitel : "umfasst"
    Musiktitel {
        int TitelID PK
        varchar Name
        varchar ISRC
        int Abspieldauer "Sekunden"
        boolean Favorit
        int GruppeID FK
        int GenreID FK
    }
    Musikgruppe {
        int GruppeID PK
        varchar Name
    }
    Musikgenre {
        int GenreID PK
        varchar Bezeichnung
    }
```

Musiktitel

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| TitelID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| ISRC | VarChar(12) | | | X | X |
| Abspieldauer | Integer (Sekunden) | | | X | |
| Favorit | Boolean (Standard: falsch) | | | X | |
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
| Bezeichnung | VarChar | | | X | X |

### Zusatz für Lernturbos: Musiker statt Musikgruppe

Ein Titel wird von 1 oder mehreren Musikern gespielt, ein Musiker spielt 0 bis viele Titel → Musiktitel:Musiker = **mc:m** (netzwerkförmig) → Zwischentabelle **MusiktitelMusiker**.

```
Musiktitel  1 ──── m  MusiktitelMusiker  mc ──── 1  Musiker
```

```mermaid
erDiagram
    Musikgenre ||--o{ Musiktitel : "umfasst"
    Musiktitel ||--|{ MusiktitelMusiker : "wird gespielt von"
    Musiker ||--o{ MusiktitelMusiker : "spielt"
    Musiktitel {
        int TitelID PK
        varchar Name
        varchar ISRC
        int Abspieldauer "Sekunden"
        boolean Favorit
        int GenreID FK
    }
    MusiktitelMusiker {
        int TitelID PK, FK
        int MusikerID PK, FK
        varchar Instrument
    }
    Musiker {
        int MusikerID PK
        varchar Vorname
        varchar Nachname
    }
    Musikgenre {
        int GenreID PK
        varchar Bezeichnung
    }
```

In Musiktitel fällt GruppeID weg. Neue Tabellen:

MusiktitelMusiker

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| TitelID | Integer | X | X | X | (X)* |
| MusikerID | Integer | X | X | X | (X)* |
| Instrument | VarChar | | | | |

Musiker

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| MusikerID | Integer | X | | X | X |
| Vorname | VarChar | | | X | |
| Nachname | VarChar | | | X | |

\* Nur die Kombination TitelID + MusikerID ist UNIQUE.

## Aufgabe 9: Ticketservice Fussballstadion «Letziturm»

**Offene Fragen an Herrn Muster (Analyse)**
- Gilt eine Saisonkarte für einen fixen Sitzplatz und alle Spiele einer Saison?
- Wie wird «städtisch» geprüft (Wohnort im Account)? Wie hoch ist der Vorzugspreis?
- Wie viele Rollstuhlnischen gibt es pro Sektor und wie sind sie nummeriert?
- Werden Verkäufe an der Abendkasse auch in der DB gespeichert?
- Darf ein Account mehrere Tickets pro Spiel kaufen (Begleitpersonen)?
- Wie lange gilt eine Sperre für gewaltbereite Besucher?

**Annahmen:** Saisonkarte = fixer Platz für eine Saison. Rollstuhlnischen sind Plätze in der vordersten Reihe mit Merkmal «Rollstuhlnische». Abendkasse-Tickets werden ohne Kunde gespeichert. Pro Spiel gibt es genau 1 Schiedsrichter und 2 Mannschaften (Heim und Gast).

**Entitäten:** Kunde, Wohnort, Sektor, Sitzplatz, Preiskategorie, Spiel, Mannschaft, Schiedsrichter, Ticket, Saisonkarte

**Beziehungen**

| Beziehung | Kardinalität | Begründung |
|---|---|---|
| Kunde : Wohnort | mc : 1 | Ein Kunde hat 1 Wohnort, ein Ort hat 0 bis viele Kunden |
| Sitzplatz : Sektor | m : 1 | Ein Sektor hat 500 Plätze, ein Platz gehört zu 1 Sektor |
| Sitzplatz : Preiskategorie | mc : 1 | Preis richtet sich nach der Nähe zum Spielfeld |
| Ticket : Spiel | mc : 1 | Ein Spiel hat 0 bis viele verkaufte Tickets |
| Ticket : Sitzplatz | mc : 1 | Ein Platz wird für viele Spiele verkauft |
| Ticket : Kunde | mc : c | Abendkasse-Tickets haben keinen Kunden |
| Spiel : Mannschaft | mc : 1 (2×) | je eine Beziehung für Heim- und Gastteam |
| Spiel : Schiedsrichter | mc : 1 | genau 1 Schiedsrichter pro Spiel |
| Saisonkarte : Kunde | mc : 1 | ein Kunde kann mehrere Saisonkarten haben |
| Saisonkarte : Sitzplatz | mc : 1 | ein Platz hat pro Saison max. 1 Saisonkarte |

Spiel:Sitzplatz wäre **mc:mc** (netzwerkförmig). **Ticket** ist die Zwischentabelle, die diese Beziehung auflöst.

```mermaid
erDiagram
    Wohnort ||--o{ Kunde : "wohnt in"
    Kunde |o--o{ Ticket : "kauft"
    Spiel ||--o{ Ticket : "für"
    Sitzplatz ||--o{ Ticket : "auf"
    Sektor ||--|{ Sitzplatz : "hat"
    Preiskategorie ||--o{ Sitzplatz : "bestimmt Preis"
    Mannschaft ||--o{ Spiel : "Heimteam"
    Mannschaft ||--o{ Spiel : "Gastteam"
    Schiedsrichter ||--o{ Spiel : "leitet"
    Kunde ||--o{ Saisonkarte : "besitzt"
    Sitzplatz ||--o{ Saisonkarte : "reserviert"
    Kunde {
        int KundeID PK
        varchar Vorname
        varchar Nachname
        date Geburtsdatum
        varchar Email
        varchar PasswortHash
        varchar Strasse
        int PLZ FK
        boolean Gesperrt
    }
    Wohnort {
        int PLZ PK
        varchar Ort
        boolean Staedtisch
    }
    Sektor {
        char SektorID PK "A, B, C, D"
        varchar Tribuene
    }
    Sitzplatz {
        int SitzplatzID PK
        char SektorID FK
        int Reihe
        int Nummer "1 bis 500"
        boolean Rollstuhlnische
        int KategorieID FK
    }
    Preiskategorie {
        int KategorieID PK
        varchar Bezeichnung
        decimal Grundpreis
    }
    Spiel {
        int SpielID PK
        date Datum
        time Anpfiff
        decimal Attraktivitaet
        int HeimteamID FK
        int GastteamID FK
        int SchiedsrichterID FK
    }
    Mannschaft {
        int MannschaftID PK
        varchar Name
    }
    Schiedsrichter {
        int SchiedsrichterID PK
        varchar Vorname
        varchar Nachname
    }
    Ticket {
        int TicketID PK
        int SpielID FK
        int SitzplatzID FK
        int KundeID FK "leer bei Abendkasse"
        decimal Preis
        varchar Verkaufsart
        datetime Verkaufszeit
    }
    Saisonkarte {
        int SaisonkarteID PK
        int KundeID FK
        int SitzplatzID FK
        varchar Saison
        decimal Preis
    }
```

**Tabellenbeschreibungen**

Kunde

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| KundeID | Integer | X | | X | X |
| Vorname | VarChar | | | X | |
| Nachname | VarChar | | | X | |
| Geburtsdatum | Date (mind. 16 Jahre) | | | X | |
| Email | VarChar | | | X | X |
| PasswortHash | VarChar | | | X | |
| Strasse | VarChar | | | X | |
| PLZ | Integer | | X | X | |
| Gesperrt | Boolean (Standard: falsch) | | | X | |

Wohnort

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| PLZ | Integer | X | | X | X |
| Ort | VarChar | | | X | |
| Staedtisch | Boolean | | | X | |

Sektor

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SektorID | Char(1): A–D | X | | X | X |
| Tribuene | VarChar | | | X | |

Sitzplatz

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SitzplatzID | Integer | X | | X | X |
| SektorID | Char(1) | | X | X | (X)* |
| Reihe | Integer | | | X | |
| Nummer | Integer (1–500) | | | X | (X)* |
| Rollstuhlnische | Boolean | | | X | |
| KategorieID | Integer | | X | X | |

\* Die Kombination SektorID + Nummer ist UNIQUE.

Preiskategorie

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| KategorieID | Integer | X | | X | X |
| Bezeichnung | VarChar | | | X | X |
| Grundpreis | Decimal | | | X | |

Spiel

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SpielID | Integer | X | | X | X |
| Datum | Date | | | X | |
| Anpfiff | Time | | | X | |
| Attraktivitaet | Decimal (Faktor, z. B. 1.0–2.0) | | | X | |
| HeimteamID | Integer | | X | X | |
| GastteamID | Integer | | X | X | |
| SchiedsrichterID | Integer | | X | X | |

Mannschaft

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| MannschaftID | Integer | X | | X | X |
| Name | VarChar | | | X | X |

Schiedsrichter

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SchiedsrichterID | Integer | X | | X | X |
| Vorname | VarChar | | | X | |
| Nachname | VarChar | | | X | |

Ticket

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| TicketID | Integer | X | | X | X |
| SpielID | Integer | | X | X | (X)* |
| SitzplatzID | Integer | | X | X | (X)* |
| KundeID | Integer | | X | | |
| Preis | Decimal | | | X | |
| Verkaufsart | VarChar (Vorverkauf / Abendkasse) | | | X | |
| Verkaufszeit | DateTime | | | X | |

\* SpielID + SitzplatzID ist UNIQUE: Jeder Platz kann pro Spiel nur einmal verkauft werden.

Saisonkarte

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SaisonkarteID | Integer | X | | X | X |
| KundeID | Integer | | X | X | |
| SitzplatzID | Integer | | X | X | (X)* |
| Saison | VarChar (z. B. 2026/27) | | | X | (X)* |
| Preis | Decimal | | | X | |

\* SitzplatzID + Saison ist UNIQUE.

**Ticketpreis:** Grundpreis der Preiskategorie × Attraktivität des Spiels, abzüglich Vorzugspreis, wenn der Wohnort städtisch ist. Der bezahlte Preis wird im Ticket gespeichert, damit er auch bei späteren Preisänderungen stimmt.
**Abendkasse ab 17:00 und Mindestalter 16:** Diese Regeln prüft die Anwendung. Die DB speichert dafür die Verkaufsart und das Geburtsdatum.

## Konklusion

Mit einer relationalen DB wird die Datenstruktur sauber, konsistent und redundanzfrei. Man bildet Entitäten (Tabellen) und verbindet sie über Beziehungen (PK → FK). Umsetzen kann man nur hierarchische und konditionelle Beziehungen, netzwerkförmige werden deshalb mit Zwischentabellen aufgelöst.
Der Nachteil: Bei Abfragen wie «Welche Personen wohnen im Kanton Zürich?» müssen die Tabellen wieder zusammengeführt werden (Join). Bei sehr grossen Datenmengen kostet das Leistung. Darum muss man je nach Problem entscheiden, ob eine relationale DB oder eine NoSQL-DB besser passt.
