# Tag 6 – Datenbankdesign üben

## Zusammenfassung

Heute habe ich an vier Beispielen geübt, wie man aus einem Text ein Datenbankdesign macht:

1. Entitäten (Tabellen) suchen
2. Attribute und Domänen festlegen
3. Primärschlüssel bestimmen
4. Beziehungen und Kardinalitäten festlegen
5. ERD zeichnen und Tabellenbeschreibungen machen

Wenn eine Beziehung **netzwerkförmig** ist (m:m), braucht es eine **Zwischentabelle**. Informationen, die zu beiden Tabellen gehören, kommen in die Zwischentabelle.

---

## Aufgabe 1: Landwirtschaft

**Entitäten:** Feld, Nutzpflanze
**Beziehung:** Ein Feld hat mehrere Pflanzen, eine Pflanze wächst auf mehreren Feldern → **mc:mc** → Zwischentabelle **Anbau**

```mermaid
erDiagram
    Feld ||--o{ Anbau : "hat"
    Nutzpflanze ||--o{ Anbau : "wird angebaut"
    Feld {
        int Feldnummer PK
        varchar Bezeichnung
        int Flaeche
    }
    Anbau {
        int Feldnummer FK
        int Pflanzennummer FK
        date Aussaatdatum
        int Flaeche
    }
    Nutzpflanze {
        int Pflanzennummer PK
        varchar Name
        varchar Erntezeit
    }
```

**Auftrag B:** Aussaatdatum und angebaute Fläche gehören zum Anbau, also kommen sie in die Zwischentabelle **Anbau**.

Feld

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Feldnummer | Integer | X | | X | X |
| Bezeichnung | VarChar | | | X | |
| Fläche | Integer | | | X | |

Nutzpflanze

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Pflanzennummer | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Erntezeit | VarChar | | | | |

Anbau

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Feldnummer | Integer | X | X | X | |
| Pflanzennummer | Integer | X | X | X | |
| Aussaatdatum | Date | | | X | |
| Fläche | Integer | | | X | |

---

## Aufgabe 2: Musiksammlung

**Entitäten:** Musiktitel, Musikgruppe, Musikgenre
**Beziehungen:**
- Ein Titel hat genau 1 Gruppe, eine Gruppe hat 0 bis viele Titel → **mc:1**
- Ein Titel hat genau 1 Genre, ein Genre hat 0 bis viele Titel → **mc:1**

```mermaid
erDiagram
    Musikgruppe ||--o{ Musiktitel : "spielt"
    Musikgenre ||--o{ Musiktitel : "hat"
    Musiktitel {
        varchar ISRC PK
        varchar Name
        int Dauer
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
        varchar Name
    }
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

**Lernturbos:** Wenn ein Titel von mehreren Musikern gespielt wird, ist die Beziehung **m:mc**. Dann braucht es eine Zwischentabelle **TitelMusiker** mit ISRC und MusikerID.

---

## Aufgabe 3: Gefahrguttransporte

### Auftrag A

- **Gefahrgut:** Stoffe, die gefährlich sind, z. B. weil sie brennen, explodieren oder giftig sind.
- **UN-Nummer:** eine Nummer mit 4 Ziffern für jeden gefährlichen Stoff. Beispiele: 1203 = Benzin, 1830 = Schwefelsäure, 0336 = Feuerwerk
- **Gefahrgutklasse:** Die Gefahrgüter sind in 9 Klassen eingeteilt, z. B. Klasse 1 = explosiv, Klasse 3 = brennbare Flüssigkeit.

### Auftrag B

**Entitäten:** Lastwagen, Gefahrgut, Depot
**Beziehungen:**
- Ein Lastwagen gehört zu genau 1 Depot, ein Depot hat mehrere Lastwagen → **mc:1**
- Ein Lastwagen fährt mehrere Gefahrgüter, ein Gefahrgut fährt in mehreren Lastwagen → **mc:mc** → Zwischentabelle **Transport**

```mermaid
erDiagram
    Depot ||--o{ Lastwagen : "hat"
    Lastwagen ||--o{ Transport : "fährt"
    Gefahrgut ||--o{ Transport : "wird transportiert"
    Depot {
        int Depotnummer PK
        varchar Standort
        int MaxLastwagen
    }
    Lastwagen {
        varchar Kontrollschild PK
        varchar Marke
        int MaxNutzlast
        int Depotnummer FK
    }
    Transport {
        varchar Kontrollschild FK
        varchar UNNummer FK
        int MengeKg
    }
    Gefahrgut {
        varchar UNNummer PK
        varchar Bezeichnung
        int Klasse
    }
```

Depot

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Depotnummer | Integer | X | | X | X |
| Standort | VarChar | | | X | |
| MaxLastwagen | Integer | | | X | |

Lastwagen

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Kontrollschild | VarChar | X | | X | X |
| Marke | VarChar | | | X | |
| MaxNutzlast (kg) | Integer | | | X | |
| Depotnummer | Integer | | X | X | |

Gefahrgut

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| UNNummer | VarChar | X | | X | X |
| Bezeichnung | VarChar | | | X | |
| Klasse | Integer | | | X | |

Transport

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Kontrollschild | VarChar | X | X | X | |
| UNNummer | VarChar | X | X | X | |
| MengeKg | Integer | | | X | |

### Auftrag C

Die Menge gehört zu einem Lastwagen **und** einem Gefahrgut, darum kommt **MengeKg** in die Zwischentabelle **Transport**.

---

## Aufgabe 4: Ticketservice Fussballstadion

**Offene Fragen an Herrn Muster:** Braucht man an der Abendkasse ein Konto? Wie wird der Preis genau berechnet? Gilt die Saisonkarte für einen festen Platz?

**Entitäten:** Kunde, Sitzplatz, Spiel, Mannschaft, Ticket
**Beziehungen:**
- Ein Spiel hat viele Sitzplätze, ein Sitzplatz wird bei vielen Spielen verkauft → **mc:mc** → Zwischentabelle **Ticket**
- Ein Kunde kauft 0 bis viele Tickets, ein Ticket gehört zu 0 oder 1 Kunde (Abendkasse ohne Konto) → **mc:c**
- Ein Spiel hat 2 Mannschaften (Heim und Gast), eine Mannschaft spielt viele Spiele

```mermaid
erDiagram
    Kunde |o--o{ Ticket : "kauft"
    Spiel ||--o{ Ticket : "hat"
    Sitzplatz ||--o{ Ticket : "gehört zu"
    Mannschaft ||--o{ Spiel : "spielt"
    Kunde {
        int KundeID PK
        varchar Name
        date Geburtsdatum
        boolean Staedtisch
        boolean Gesperrt
        boolean Saisonkarte
    }
    Sitzplatz {
        int SitzplatzID PK
        varchar Sektor
        int Reihe
        int Nummer
        boolean Rollstuhl
    }
    Spiel {
        int SpielID PK
        date Datum
        int HeimteamID FK
        int GastteamID FK
        varchar Schiedsrichter
    }
    Mannschaft {
        int MannschaftID PK
        varchar Name
    }
    Ticket {
        int TicketID PK
        int KundeID FK
        int SpielID FK
        int SitzplatzID FK
        decimal Preis
    }
```

Kunde

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| KundeID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Geburtsdatum | Date | | | X | |
| Städtisch | Boolean | | | X | |
| Gesperrt | Boolean | | | X | |
| Saisonkarte | Boolean | | | X | |

Sitzplatz

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SitzplatzID | Integer | X | | X | X |
| Sektor (A–D) | VarChar | | | X | |
| Reihe | Integer | | | X | |
| Nummer (1–500) | Integer | | | X | |
| Rollstuhl | Boolean | | | X | |

Spiel

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| SpielID | Integer | X | | X | X |
| Datum | Date | | | X | |
| HeimteamID | Integer | | X | X | |
| GastteamID | Integer | | X | X | |
| Schiedsrichter | VarChar | | | X | |

Mannschaft

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| MannschaftID | Integer | X | | X | X |
| Name | VarChar | | | X | X |

Ticket

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| TicketID | Integer | X | | X | X |
| KundeID | Integer | | X | | |
| SpielID | Integer | | X | X | |
| SitzplatzID | Integer | | X | X | |
| Preis | Decimal | | | X | |
