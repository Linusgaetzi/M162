# Tag 6 – Datenbankdesign: ERD und Tabellenbeschreibungen

## Zusammenfassung

Vorgehen bei jeder Aufgabe: Entitäten finden → Attribute und Domänen → Schlüssel → Beziehungen und Kardinalitäten → ERD (netzwerkförmige Beziehungen mit Zwischentabelle auflösen) → Tabellenbeschreibungen.
Informationen, die zur **Kombination** von zwei Entitäten gehören (z. B. Aussaatdatum, Menge), kommen in die **Zwischentabelle**.

---

## Aufgabe 1: Landwirtschaft – Felder und Nutzpflanzen

**Entitäten:** Feld, Nutzpflanze
**Schlüssel:** Feldnummer und Pflanzennummer (laut Vorgabe eindeutig)
**Beziehung:** Feld mc ──── mc Nutzpflanze (netzwerkförmig) → Zwischentabelle **Anbau**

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
        int AnbauID PK
        int Feldnummer FK
        int Pflanzennummer FK
        date Aussaatdatum
        int AngebauteFlaeche "m2"
    }
    Nutzpflanze {
        int Pflanzennummer PK
        varchar Name
        varchar Erntezeit
    }
```

**Auftrag B:** Aussaatdatum und angebaute Fläche gehören zum Anbau (diese Pflanze auf diesem Feld) → Attribute der Zwischentabelle **Anbau**.
**Lernturbo:** Damit dieselbe Pflanze mehrmals auf dem gleichen Feld angebaut werden kann, bekommt Anbau eine eigene **AnbauID** als PK.

| Feld | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Feldnummer | Integer | X | | X | X |
| Bezeichnung | VarChar(50) | | | X | |
| Fläche | Integer (m², > 0) | | | X | |

| Nutzpflanze | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Pflanzennummer | Integer | X | | X | X |
| Name | VarChar(50) | | | X | |
| Erntezeit | VarChar(30) | | | | |

| Anbau | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| AnbauID | Integer | X | | X | X |
| Feldnummer | Integer | | X | X | |
| Pflanzennummer | Integer | | X | X | |
| Aussaatdatum | Date | | | X | |
| AngebauteFläche | Integer (m², > 0) | | | X | |

---

## Aufgabe 2: Musiksammlung

**Entitäten:** Musiktitel, Musikgruppe, Musikgenre
**Schlüssel:** ISRC beim Musiktitel (weltweit eindeutig), sonst künstliche IDs
**Beziehungen:** Musiktitel mc ──── 1 Musikgruppe, Musiktitel mc ──── 1 Musikgenre (beide hierarchisch, keine Zwischentabelle nötig)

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

| Musiktitel | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| ISRC | Char(12) | X | | X | X |
| Name | VarChar(100) | | | X | |
| Abspieldauer | Integer (Sek., > 0) | | | X | |
| Favorit | Boolean | | | X | |
| GruppeID | Integer | | X | X | |
| GenreID | Integer | | X | X | |

| Musikgruppe / Musikgenre | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| GruppeID / GenreID | Integer | X | | X | X |
| Name / Bezeichnung | VarChar(100) | | | X | X |

**Lernturbo:** Musiker statt Gruppe → Musiktitel mc ──── m Musiker (netzwerkförmig) → Zwischentabelle **TitelMusiker**

```mermaid
erDiagram
    Musiktitel ||--|{ TitelMusiker : "wird gespielt von"
    Musiker ||--o{ TitelMusiker : "spielt"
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
```

---

## Aufgabe 3: Gefahrguttransporte

### Auftrag A: Recherche

- **Gefahrgut:** Stoffe, die beim Transport Menschen, Tiere oder Umwelt gefährden können (brennbar, explosiv, giftig, ätzend). Regeln für die Strasse: **ADR**.
- **UN-Nummer:** vierstellige Nummer, die einen gefährlichen Stoff eindeutig kennzeichnet (steht auf der orangen Warntafel). Beispiele: **1203** Benzin, **1830** Schwefelsäure, **0336** Feuerwerkskörper.
- **Gefahrgutklasse:** Einteilung nach Hauptgefahr in 9 Klassen, z. B. 1 = explosiv, 3 = entzündbare Flüssigkeiten, 8 = ätzend.

### Auftrag B: Datenbankdesign

**Entitäten:** Lastwagen, Gefahrgut, Fahrzeugdepot
**Schlüssel:** Kontrollschild, UN-Nummer, Depotnummer (Char(4) bei der UN-Nummer, weil sie mit 0 beginnen kann)
**Beziehungen:**
- Lastwagen mc ──── 1 Fahrzeugdepot (hierarchisch)
- Lastwagen mc ──── mc Gefahrgut (netzwerkförmig) → Zwischentabelle **Transport**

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
        int MengeKg
    }
    Gefahrgut {
        char UNNummer PK
        varchar Bezeichnung
        varchar Gefahrgutklasse
    }
```

| Fahrzeugdepot | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Depotnummer | Integer | X | | X | X |
| Standort | VarChar(50) | | | X | |
| MaxAnzahlLastwagen | Integer (> 0) | | | X | |

| Lastwagen | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Kontrollschild | VarChar(10) | X | | X | X |
| Marke | VarChar(30) | | | X | |
| MaxNutzlast | Integer (kg, > 0) | | | X | |
| Depotnummer | Integer | | X | X | |

| Gefahrgut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| UNNummer | Char(4) | X | | X | X |
| Bezeichnung | VarChar(100) | | | X | |
| Gefahrgutklasse | VarChar(4) | | | X | |

| Transport | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Kontrollschild | VarChar(10) | X | X | X | (X)* |
| UNNummer | Char(4) | X | X | X | (X)* |
| MengeKg | Integer (kg, > 0) | | | X | |

\* Nur die Kombination ist eindeutig.

### Auftrag C

Die Menge hängt von Lastwagen **und** Gefahrgut ab → Attribut **MengeKg** in der Zwischentabelle **Transport**.

---

## Aufgabe 4: Ticketservice Fussballstadion «Letziturm»

### Analyse: Annahmen (Fragen an Herrn Muster)

| Offene Frage | Annahme |
|---|---|
| Woran erkennt man städtische Besucher? | Attribut Städtisch im Kundenkonto |
| Wie wird der Preis berechnet? | Grundpreis der Platzkategorie × Attraktivität des Spiels |
| Braucht man an der Abendkasse ein Konto? | Nein, Ticket ohne Kunde möglich |
| Gilt eine Saisonkarte für einen fixen Platz? | Ja, ein Platz pro Saison |
| Wie viele Schiedsrichter werden gespeichert? | Nur der Hauptschiedsrichter |

### Beziehungen

| Beziehung | Kardinalität |
|---|---|
| Sektor – Sitzplatz | 1 : m |
| Preiskategorie – Sitzplatz | 1 : mc |
| Mannschaft – Spiel (Heim / Gast) | je 1 : mc |
| Schiedsrichter – Spiel | 1 : mc |
| Spiel – Sitzplatz | mc : mc → Zwischentabelle **Ticket** |
| Kunde – Ticket | c : mc (kein Kunde bei Abendkasse) |
| Kunde – Sitzplatz | mc : mc → Zwischentabelle **Saisonkarte** |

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
        boolean Staedtisch
        boolean Gesperrt
    }
    Sektor {
        char SektorID PK "A-D"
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
        varchar Name
    }
    Spiel {
        int SpielID PK
        datetime Anpfiff
        decimal Attraktivitaet
        int HeimteamID FK
        int GastteamID FK
        int SchiedsrichterID FK
    }
    Ticket {
        int TicketID PK
        int SpielID FK
        int SitzplatzID FK
        int KundeID FK
        decimal Preis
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

| Kunde | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| KundeID | Integer | X | | X | X |
| Vorname, Nachname | VarChar(50) | | | X | |
| Geburtsdatum | Date (mind. 16 Jahre) | | | X | |
| Email | VarChar(100) | | | X | X |
| Städtisch | Boolean | | | X | |
| Gesperrt | Boolean | | | X | |

| Sitzplatz | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SitzplatzID | Integer | X | | X | X |
| SektorID | Char(1) (A–D) | | X | X | (X)* |
| KategorieID | Integer | | X | X | |
| Reihe | Integer | | | X | |
| Nummer | Integer (1–500) | | | X | (X)* |
| Rollstuhlnische | Boolean | | | X | |

| Spiel | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SpielID | Integer | X | | X | X |
| Anpfiff | DateTime | | | X | |
| Attraktivität | Decimal(3,2) | | | X | |
| HeimteamID, GastteamID | Integer | | X | X | |
| SchiedsrichterID | Integer | | X | X | |

| Ticket | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| TicketID | Integer | X | | X | X |
| SpielID | Integer | | X | X | (X)** |
| SitzplatzID | Integer | | X | X | (X)** |
| KundeID | Integer (leer bei Abendkasse) | | X | | |
| Preis | Decimal(6,2) | | | X | |
| Verkaufskanal | VarChar (Vorverkauf / Abendkasse) | | | X | |

| Saisonkarte | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SaisonkarteID | Integer | X | | X | X |
| KundeID | Integer | | X | X | |
| SitzplatzID | Integer | | X | X | (X)*** |
| Saison | Char(9) (z. B. 2026/2027) | | | X | (X)*** |
| Preis | Decimal(7,2) | | | X | |

Sektor (SektorID), Preiskategorie (KategorieID, Bezeichnung, Grundpreis), Mannschaft (MannschaftID, Name) und Schiedsrichter (SchiedsrichterID, Name) sind einfache Tabellen mit Integer- bzw. Char-PK.

\* Sektor + Nummer eindeutig · \*\* ein Platz pro Spiel nur einmal verkauft · \*\*\* ein Platz pro Saison nur einmal vergeben
