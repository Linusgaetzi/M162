# Tag 6 – Datenbankdesign: ERD und Tabellenbeschreibungen

## Zusammenfassung

Heute wurde das Vorgehen von Tag 5 an vier grösseren Fallbeispielen geübt. Das Vorgehen ist jedes Mal gleich:

1. **Analyse:** Vorgaben lesen, offene Fragen klären
2. **Entitäten** finden (meistens die Nomen in den Vorgaben)
3. **Attribute** und **Domänen** (Datentyp, Wertebereich) festlegen
4. **Schlüssel** bestimmen: Welches Attribut ist eindeutig? Sonst eine künstliche ID verwenden.
5. **Beziehungen** und **Kardinalitäten** (Zehnder: 1, c, m, mc) definieren
6. **ERM** zeichnen, netzwerkförmige Beziehungen auflösen → **ERD**
7. **Tabellenbeschreibungen** erstellen (Domäne, PK, FK, NOT NULL, UNIQUE)

**Wichtig:** Informationen, die zur *Kombination* von zwei Entitäten gehören (z. B. Aussaatdatum eines Anbaus oder Menge eines Transports), gehören weder in die eine noch in die andere Tabelle, sondern in die **Zwischentabelle**.

---

## Aufgabe 1: Landwirtschaft – Felder und Nutzpflanzen

### Auftrag A: Datenbankdesign

**Entitäten:** Feld, Nutzpflanze

| Entität | Attribut | Domäne | Beispiel |
|---|---|---|---|
| Feld | Feldnummer | Integer, positiv | 12 |
| Feld | Bezeichnung | VarChar(50) | Hinterer Acker |
| Feld | Fläche | Integer, in m², > 0 | 25000 |
| Nutzpflanze | Pflanzennummer | Integer, positiv | 3 |
| Nutzpflanze | Name | VarChar(50) | Weizen |
| Nutzpflanze | Erntezeit | VarChar(30) | Juli–August |

**Schlüssel:** Feldnummer (Feld) und Pflanzennummer (Nutzpflanze), weil beide laut Vorgabe eindeutig sind. Bezeichnung und Name kommen nicht in Frage, weil sie doppelt vorkommen könnten.

**Beziehung:** Auf einem Feld können keine, eine oder mehrere Nutzpflanzen wachsen (ein Feld kann z. B. brach liegen). Eine Nutzpflanze kann auf keinem, einem oder mehreren Feldern angebaut werden → **mc:mc** (netzwerkförmig).

ERM:

```
Feld  mc ──────── mc  Nutzpflanze
```

```mermaid
erDiagram
    Feld }o--o{ Nutzpflanze : "wird angebaut auf"
```

ERD mit der Zwischentabelle **Anbau**:

```
Feld  1 ──── mc  Anbau  mc ──── 1  Nutzpflanze
```

```mermaid
erDiagram
    Feld ||--o{ Anbau : "hat"
    Nutzpflanze ||--o{ Anbau : "wird angebaut in"
    Feld {
        int Feldnummer PK
        varchar Bezeichnung
        int Flaeche "m2"
    }
    Anbau {
        int Feldnummer PK, FK
        int Pflanzennummer PK, FK
    }
    Nutzpflanze {
        int Pflanzennummer PK
        varchar Name
        varchar Erntezeit
    }
```

**Tabellenbeschreibungen**

Feld

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Feldnummer | Integer | X | | X | X |
| Bezeichnung | VarChar(50) | | | X | |
| Fläche | Integer (m², > 0) | | | X | |

Nutzpflanze

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Pflanzennummer | Integer | X | | X | X |
| Name | VarChar(50) | | | X | |
| Erntezeit | VarChar(30) | | | | |

Anbau

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Feldnummer | Integer | X | X | X | (X)* |
| Pflanzennummer | Integer | X | X | X | (X)* |

\* Nur die Kombination aus Feldnummer und Pflanzennummer muss eindeutig sein.

### Auftrag B: Aussaatdatum und angebaute Fläche

Das Aussaatdatum und die angebaute Fläche gehören **weder zum Feld noch zur Pflanze**, sondern zu einem bestimmten Anbau (diese Pflanze auf diesem Feld). Deshalb kommen sie als Attribute in die Zwischentabelle **Anbau**.

### Zusatz für Lernturbos: Zwischentabelle Anbau

Problem: Wird dieselbe Pflanze in einem späteren Jahr nochmals auf dem gleichen Feld angebaut, wäre die Kombination Feldnummer + Pflanzennummer doppelt. Darum bekommt der Anbau eine eigene **AnbauID** als Primärschlüssel (alternativ: Aussaatdatum in den PK aufnehmen).

```mermaid
erDiagram
    Feld ||--o{ Anbau : "hat"
    Nutzpflanze ||--o{ Anbau : "wird angebaut in"
    Anbau {
        int AnbauID PK
        int Feldnummer FK
        int Pflanzennummer FK
        date Aussaatdatum
        int AngebauteFlaeche "m2"
    }
```

Anbau

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| AnbauID | Integer | X | | X | X |
| Feldnummer | Integer | | X | X | (X)* |
| Pflanzennummer | Integer | | X | X | (X)* |
| Aussaatdatum | Date | | | X | (X)* |
| AngebauteFläche | Integer (m², > 0) | | | X | |

\* Feldnummer + Pflanzennummer + Aussaatdatum zusammen sind eindeutig.
Bemerkung: Die angebaute Fläche darf nicht grösser sein als die Fläche des Feldes.

---

## Aufgabe 2: Musiksammlung

**Entitäten:** Musiktitel, Musikgruppe, Musikgenre

| Entität | Attribut | Domäne | Beispiel |
|---|---|---|---|
| Musiktitel | ISRC | Char(12) | USUM71703861 |
| Musiktitel | Name | VarChar(100) | Believer |
| Musiktitel | Abspieldauer | Integer, Sekunden, > 0 | 204 |
| Musiktitel | Favorit | Boolean (ja / nein) | ja |
| Musikgruppe | GruppeID | Integer | 2 |
| Musikgruppe | Name | VarChar(100) | Imagine Dragons |
| Musikgenre | GenreID | Integer | 1 |
| Musikgenre | Bezeichnung | VarChar(30) | Pop |

**Schlüssel:** Beim Musiktitel ist der **ISRC-Code** weltweit eindeutig und eignet sich als PK. Der Name nicht (viele Songs heissen gleich). Für Gruppe und Genre wird eine künstliche ID verwendet, weil Namen sich ändern oder doppelt vorkommen können.

**Beziehungen:**
- Ein Musiktitel wird von genau 1 Gruppe gespielt, eine Gruppe hat keine, einen oder mehrere Titel → **Musiktitel mc ──── 1 Musikgruppe** (hierarchisch)
- Ein Musiktitel gehört genau 1 Genre an, ein Genre hat keine, einen oder mehrere Titel → **Musiktitel mc ──── 1 Musikgenre** (hierarchisch)

Da es keine netzwerkförmige Beziehung gibt, braucht es keine Zwischentabelle.

```mermaid
erDiagram
    Musikgruppe ||--o{ Musiktitel : "spielt"
    Musikgenre ||--o{ Musiktitel : "umfasst"
    Musiktitel {
        char ISRC PK
        varchar Name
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

**Tabellenbeschreibungen**

Musiktitel

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| ISRC | Char(12) | X | | X | X |
| Name | VarChar(100) | | | X | |
| Abspieldauer | Integer (Sek., > 0) | | | X | |
| Favorit | Boolean (Standard: nein) | | | X | |
| GruppeID | Integer | | X | X | |
| GenreID | Integer | | X | X | |

Musikgruppe

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| GruppeID | Integer | X | | X | X |
| Name | VarChar(100) | | | X | X |

Musikgenre

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| GenreID | Integer | X | | X | X |
| Bezeichnung | VarChar(30) | | | X | X |

### Zusatz für Lernturbos: Musiker statt Musikgruppe

Jetzt kann ein Titel von einem oder mehreren Musikern gespielt werden, und ein Musiker spielt keinen, einen oder mehrere Titel → **Musiktitel mc ──── m Musiker** (netzwerkförmig). Die Musikgruppe fällt weg, dafür gibt es die Zwischentabelle **TitelMusiker**.

```
Musiktitel  1 ──── m  TitelMusiker  mc ──── 1  Musiker
```

```mermaid
erDiagram
    Musiktitel ||--|{ TitelMusiker : "wird gespielt von"
    Musiker ||--o{ TitelMusiker : "spielt"
    Musikgenre ||--o{ Musiktitel : "umfasst"
    Musiktitel {
        char ISRC PK
        varchar Name
        int Abspieldauer "Sekunden"
        boolean Favorit
        int GenreID FK
    }
    TitelMusiker {
        char ISRC PK, FK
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

Musiker

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| MusikerID | Integer | X | | X | X |
| Vorname | VarChar(50) | | | X | |
| Nachname | VarChar(50) | | | X | |

TitelMusiker

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| ISRC | Char(12) | X | X | X | (X)* |
| MusikerID | Integer | X | X | X | (X)* |
| Instrument | VarChar(30) | | | | |

\* Nur die Kombination ISRC + MusikerID ist eindeutig. Das Attribut Instrument (z. B. Gitarre bei Steve Lukather) ist optional und gehört zur Kombination Titel/Musiker.

---

## Aufgabe 3: Gefahrguttransporte

### Auftrag A: Recherche

- **Gefahrgut:** Stoffe und Gegenstände, die beim Transport eine Gefahr für Menschen, Tiere oder die Umwelt sein können, z. B. weil sie brennbar, explosiv, giftig oder ätzend sind. Für den Transport auf der Strasse gelten in der Schweiz und Europa die Vorschriften des **ADR**.
- **UN-Nummer:** eine vierstellige Nummer der Vereinten Nationen, die einen gefährlichen Stoff eindeutig kennzeichnet. Sie steht auf der orangen Warntafel am Lastwagen (unten; oben steht die Nummer zur Gefahr).
  - UN 1203 – Benzin
  - UN 1830 – Schwefelsäure
  - UN 0336 – Feuerwerkskörper
- **Gefahrgutklasse:** Einteilung der Gefahrgüter nach ihrer Hauptgefahr in 9 Klassen, z. B. Klasse 1 = explosive Stoffe (Feuerwerk), Klasse 3 = entzündbare flüssige Stoffe (Benzin), Klasse 8 = ätzende Stoffe (Schwefelsäure). Manche Klassen haben Unterklassen, z. B. 1.4 oder 2.1.

### Auftrag B: Datenbankdesign

**Entitäten:** Lastwagen, Gefahrgut, Fahrzeugdepot

| Entität | Attribut | Domäne | Beispiel |
|---|---|---|---|
| Lastwagen | Kontrollschild | VarChar(10) | ZH 123456 |
| Lastwagen | Marke | VarChar(30) | Scania |
| Lastwagen | MaxNutzlast | Integer, kg, > 0 | 18000 |
| Gefahrgut | UNNummer | Char(4) | 1203 |
| Gefahrgut | Bezeichnung | VarChar(100) | Benzin |
| Gefahrgut | Gefahrgutklasse | VarChar(4) | 3 |
| Fahrzeugdepot | Depotnummer | Integer | 1 |
| Fahrzeugdepot | Standort | VarChar(50) | Dietikon |
| Fahrzeugdepot | MaxAnzahlLastwagen | Integer, > 0 | 20 |

**Schlüssel:** Kontrollschild, UN-Nummer und Depotnummer sind laut Vorgabe eindeutig und werden als PK verwendet. Die UN-Nummer ist Char(4) und kein Integer, weil sie mit 0 beginnen kann (0336).

**Beziehungen:**
- Ein Lastwagen ist genau 1 Depot zugeordnet, in einem Depot stehen keine, einer oder mehrere Lastwagen → **Lastwagen mc ──── 1 Fahrzeugdepot** (hierarchisch)
- Ein Lastwagen transportiert keine, eines oder mehrere Gefahrgüter, ein Gefahrgut wird mit keinem, einem oder mehreren Lastwagen transportiert → **Lastwagen mc ──── mc Gefahrgut** (netzwerkförmig) → Zwischentabelle **Transport**

ERM:

```mermaid
erDiagram
    Fahrzeugdepot ||--o{ Lastwagen : "stationiert"
    Lastwagen }o--o{ Gefahrgut : "transportiert"
```

ERD:

```
Fahrzeugdepot  1 ──── mc  Lastwagen  1 ──── mc  Transport  mc ──── 1  Gefahrgut
```

```mermaid
erDiagram
    Fahrzeugdepot ||--o{ Lastwagen : "stationiert"
    Lastwagen ||--o{ Transport : "fährt"
    Gefahrgut ||--o{ Transport : "wird transportiert in"
    Fahrzeugdepot {
        int Depotnummer PK
        varchar Standort
        int MaxAnzahlLastwagen
    }
    Lastwagen {
        varchar Kontrollschild PK
        varchar Marke
        int MaxNutzlast "kg"
        int Depotnummer FK
    }
    Transport {
        varchar Kontrollschild PK, FK
        char UNNummer PK, FK
        int MengeKg "Auftrag C"
    }
    Gefahrgut {
        char UNNummer PK
        varchar Bezeichnung
        varchar Gefahrgutklasse
    }
```

**Tabellenbeschreibungen**

Fahrzeugdepot

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Depotnummer | Integer | X | | X | X |
| Standort | VarChar(50) | | | X | |
| MaxAnzahlLastwagen | Integer (> 0) | | | X | |

Lastwagen

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Kontrollschild | VarChar(10) | X | | X | X |
| Marke | VarChar(30) | | | X | |
| MaxNutzlast | Integer (kg, > 0) | | | X | |
| Depotnummer | Integer | | X | X | |

Gefahrgut

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| UNNummer | Char(4) | X | | X | X |
| Bezeichnung | VarChar(100) | | | X | |
| Gefahrgutklasse | VarChar(4) (1 bis 9, evtl. mit Unterklasse) | | | X | |

Transport

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Kontrollschild | VarChar(10) | X | X | X | (X)* |
| UNNummer | Char(4) | X | X | X | (X)* |
| MengeKg | Integer (kg, > 0) | | | X | |

\* Nur die Kombination ist eindeutig.

### Auftrag C: Menge in Kilogramm

Die Menge hängt von **beiden** Entitäten ab (wie viel *dieses* Gefahrgut auf *diesem* Lastwagen). Darum kommt das Attribut **MengeKg** in die Zwischentabelle **Transport** (siehe oben). Die Menge darf nicht grösser sein als die MaxNutzlast des Lastwagens.

Bemerkung: Sollen mehrere Fahrten mit dem gleichen Lastwagen und Gefahrgut gespeichert werden, braucht Transport zusätzlich ein Datum oder eine eigene TransportID als Primärschlüssel.

---

## Aufgabe 4: Ticketservice Fussballstadion «Letziturm»

### Analyse: offene Fragen an Herrn Felix Muster

Einige Punkte sind in den Vorgaben nicht klar. Für das Design wurden folgende **Annahmen** getroffen:

| Frage | Annahme |
|---|---|
| Wie viele Reihen hat ein Sektor? | Wird pro Sitzplatz gespeichert (Attribut Reihe). |
| Woran erkennt man städtische Besucher? | Am Wohnort im Kundenkonto (Attribut Städtisch ja/nein). |
| Wie wird der Ticketpreis berechnet? | Grundpreis der Preiskategorie (Nähe zum Spielfeld) × Attraktivitätsfaktor des Spiels, mit Rabatt für städtische Besucher. |
| Brauchen Käufer an der Abendkasse ein Konto? | Nein, ein Ticket kann ohne Kunde verkauft werden. |
| Gilt eine Saisonkarte für einen fixen Sitzplatz? | Ja, für einen Sitzplatz und eine Saison. |
| Zählen die Rollstuhlnischen zu den 500 Plätzen? | Ja, sie ersetzen Sitzplätze in der vordersten Reihe (Attribut Rollstuhlnische). |
| Wie viele Schiedsrichter werden gespeichert? | Nur der Hauptschiedsrichter. |

### Entitäten, Attribute und Domänen

| Entität | Attribute (Domäne) |
|---|---|
| Kunde | KundeID (Integer), Vorname, Nachname (VarChar), Geburtsdatum (Date, mind. 16 Jahre), E-Mail (VarChar, eindeutig), PLZ (Integer), Ort (VarChar), Städtisch (Boolean), Gesperrt (Boolean) |
| Sektor | SektorID (Char(1): A, B, C, D), Bezeichnung (VarChar) |
| Preiskategorie | KategorieID (Integer), Bezeichnung (VarChar), Grundpreis (Decimal, CHF) |
| Sitzplatz | SitzplatzID (Integer), Reihe (Integer), Nummer (Integer 1–500), Rollstuhlnische (Boolean) |
| Mannschaft | MannschaftID (Integer), Name (VarChar) |
| Schiedsrichter | SchiedsrichterID (Integer), Vorname, Nachname (VarChar) |
| Spiel | SpielID (Integer), Datum (Date), Anpfiff (Time), Attraktivität (Decimal, z. B. 1.0–2.0) |
| Ticket | TicketID (Integer), Preis (Decimal), Kaufzeitpunkt (DateTime), Verkaufskanal (VarChar: Vorverkauf / Abendkasse) |
| Saisonkarte | SaisonkarteID (Integer), Saison (Char(9), z. B. 2026/2027), Preis (Decimal) |

**Schlüssel:** Für fast alle Entitäten wird eine künstliche ID verwendet. Der Sektor hat mit A–D bereits einen eindeutigen Buchstaben. Ein Sitzplatz wäre auch über Sektor + Nummer eindeutig. Für Ticket ist die Kombination Spiel + Sitzplatz eindeutig (ein Platz kann pro Spiel nur einmal verkauft werden).

### Beziehungen

| Beziehung | Kardinalität | Erklärung |
|---|---|---|
| Sektor – Sitzplatz | 1 : m | Ein Sektor hat 500 Plätze, ein Platz gehört zu genau 1 Sektor. |
| Preiskategorie – Sitzplatz | 1 : mc | Jeder Platz hat genau 1 Kategorie. |
| Mannschaft – Spiel (Heim) | 1 : mc | Ein Spiel hat genau 1 Heimteam. |
| Mannschaft – Spiel (Gast) | 1 : mc | Ein Spiel hat genau 1 Gastteam. |
| Schiedsrichter – Spiel | 1 : mc | Ein Spiel hat genau 1 Schiedsrichter. |
| Spiel – Sitzplatz | mc : mc | Netzwerkförmig → aufgelöst mit **Ticket**. |
| Kunde – Ticket | c : mc | Ein Ticket gehört zu keinem (Abendkasse) oder 1 Kunden. |
| Kunde – Sitzplatz (Saison) | mc : mc | Netzwerkförmig → aufgelöst mit **Saisonkarte**. |

ERD:

```mermaid
erDiagram
    Sektor ||--|{ Sitzplatz : "umfasst"
    Preiskategorie ||--o{ Sitzplatz : "bestimmt Preis von"
    Mannschaft ||--o{ Spiel : "Heimteam"
    Mannschaft ||--o{ Spiel : "Gastteam"
    Schiedsrichter ||--o{ Spiel : "pfeift"
    Spiel ||--o{ Ticket : "hat"
    Sitzplatz ||--o{ Ticket : "wird verkauft als"
    Kunde |o--o{ Ticket : "kauft"
    Kunde ||--o{ Saisonkarte : "besitzt"
    Sitzplatz ||--o{ Saisonkarte : "ist reserviert für"
    Kunde {
        int KundeID PK
        varchar Vorname
        varchar Nachname
        date Geburtsdatum
        varchar Email UK
        int PLZ
        varchar Ort
        boolean Staedtisch
        boolean Gesperrt
    }
    Sektor {
        char SektorID PK "A-D"
        varchar Bezeichnung
    }
    Preiskategorie {
        int KategorieID PK
        varchar Bezeichnung
        decimal Grundpreis
    }
    Sitzplatz {
        int SitzplatzID PK
        char SektorID FK
        int KategorieID FK
        int Reihe
        int Nummer "1-500"
        boolean Rollstuhlnische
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
    Spiel {
        int SpielID PK
        date Datum
        time Anpfiff
        decimal Attraktivitaet
        int HeimteamID FK
        int GastteamID FK
        int SchiedsrichterID FK
    }
    Ticket {
        int TicketID PK
        int SpielID FK
        int SitzplatzID FK
        int KundeID FK "leer bei Abendkasse"
        decimal Preis
        datetime Kaufzeitpunkt
        varchar Verkaufskanal
    }
    Saisonkarte {
        int SaisonkarteID PK
        int KundeID FK
        int SitzplatzID FK
        char Saison
        decimal Preis
    }
```

### Tabellenbeschreibungen

Kunde

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| KundeID | Integer | X | | X | X |
| Vorname | VarChar(50) | | | X | |
| Nachname | VarChar(50) | | | X | |
| Geburtsdatum | Date (mind. 16 Jahre alt) | | | X | |
| E-Mail | VarChar(100) | | | X | X |
| PLZ | Integer (4-stellig) | | | X | |
| Ort | VarChar(50) | | | X | |
| Städtisch | Boolean | | | X | |
| Gesperrt | Boolean (Standard: nein) | | | X | |

Sektor

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SektorID | Char(1) (A, B, C, D) | X | | X | X |
| Bezeichnung | VarChar(30) | | | | |

Preiskategorie

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| KategorieID | Integer | X | | X | X |
| Bezeichnung | VarChar(30) | | | X | X |
| Grundpreis | Decimal(6,2) (CHF) | | | X | |

Sitzplatz

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SitzplatzID | Integer | X | | X | X |
| SektorID | Char(1) | | X | X | (X)* |
| KategorieID | Integer | | X | X | |
| Reihe | Integer (> 0) | | | X | |
| Nummer | Integer (1–500) | | | X | (X)* |
| Rollstuhlnische | Boolean | | | X | |

\* SektorID + Nummer zusammen sind eindeutig.

Mannschaft

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| MannschaftID | Integer | X | | X | X |
| Name | VarChar(50) | | | X | X |

Schiedsrichter

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SchiedsrichterID | Integer | X | | X | X |
| Vorname | VarChar(50) | | | X | |
| Nachname | VarChar(50) | | | X | |

Spiel

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SpielID | Integer | X | | X | X |
| Datum | Date | | | X | |
| Anpfiff | Time | | | X | |
| Attraktivität | Decimal(3,2) (z. B. 1.00–2.00) | | | X | |
| HeimteamID | Integer | | X | X | |
| GastteamID | Integer (≠ HeimteamID) | | X | X | |
| SchiedsrichterID | Integer | | X | X | |

Ticket

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| TicketID | Integer | X | | X | X |
| SpielID | Integer | | X | X | (X)* |
| SitzplatzID | Integer | | X | X | (X)* |
| KundeID | Integer | | X | | |
| Preis | Decimal(6,2) | | | X | |
| Kaufzeitpunkt | DateTime | | | X | |
| Verkaufskanal | VarChar(15) (Vorverkauf / Abendkasse) | | | X | |

\* SpielID + SitzplatzID zusammen sind eindeutig: Ein Platz kann pro Spiel nur einmal verkauft werden. KundeID ist leer, wenn das Ticket an der Abendkasse verkauft wurde.

Saisonkarte

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SaisonkarteID | Integer | X | | X | X |
| KundeID | Integer | | X | X | |
| SitzplatzID | Integer | | X | X | (X)* |
| Saison | Char(9) (z. B. 2026/2027) | | | X | (X)* |
| Preis | Decimal(7,2) | | | X | |

\* SitzplatzID + Saison zusammen sind eindeutig: Ein Platz kann pro Saison nur an eine Person vergeben werden.

**Regeln, die die Anwendung prüfen muss:**
- Ein Konto kann nur eröffnen, wer mindestens 16 Jahre alt ist.
- Gesperrte Kunden (Gesperrt = ja) dürfen keine Tickets kaufen.
- Ab 17:00 Uhr am Spieltag werden die freien Plätze an der Abendkasse verkauft (Verkaufskanal = Abendkasse).
- Plätze, für die es eine Saisonkarte gibt, dürfen nicht als Einzelticket verkauft werden.
