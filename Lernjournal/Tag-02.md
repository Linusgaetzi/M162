# Tag 2 – Zahlensysteme und Datentypen

## Zahlensysteme

| System | Basis | Zeichen | Beispiel |
|---|---|---|---|
| Binär (B) | 2 | 0, 1 | 0110'1011B |
| Dezimal (D) | 10 | 0–9 | 2025D |
| Hexadezimal (H) | 16 | 0–9, A–F | FF3CH oder 0xFF3C |

Eine Hex-Ziffer sind 4 Bit, z. B. 1111B = FH.

## Aufgaben Zahlenumwandlung (Unsigned)

1. 27D in Binär → **0001'1011**
2. 1001'0011B in Dezimal → **147**
3. 1011'0111B in Hex → **B7**
4. 3DH in Binär → **0011'1101**

## Aufgaben Zahlenumwandlung (Signed)

1. 27D in 8-Bit Signed → **0001'1011** (positiv, also gleich wie Unsigned)
2. 1001'0011B Signed in Dezimal → **-109** (erstes Bit ist 1, also negativ: Bits umkehren und 1 addieren)

## Datentypen

| Datentyp | Inhalt | Beispiel |
|---|---|---|
| Integer (signed) | ganze Zahlen mit Vorzeichen | -2, 0, 5 |
| Integer (unsigned) | ganze Zahlen ohne Vorzeichen | 0, 1, 2 |
| Float | Kommazahlen | -2.1426 |
| Boolean | wahr oder falsch | true, false |
| Char | ein Zeichen | A, ?, 1 |
| String / VarChar | Text | "Hello World!" |

## Aufgaben Datentypen und Wertebereich

1. 16 Bit unsigned → **0 bis 65'535**
2. 16 Bit signed → **-32'768 bis 32'767**
3. 8-Bit Character → **256 Zeichen**
4. Bits für 0 bis 999'999 → **20 Bit**
5. Bits für -999 bis 999 → **11 Bit**
6. Redundanz bei 0–999 mit 16 Bit → **6 Bit** (nötig wären 10 Bit)
7. 101101B normalisiert → **1,01101B × 2^5**
8. Float 300'000'000 + 1 → bleibt **300'000'000**, weil ein Float bei so grossen Zahlen nicht genau genug ist.
9. 100'000 Booleans → theoretisch **12,5 KB** (1 Bit pro Wert), real **100 KB** (1 Byte pro Wert)
10. Wochentag als Integer (4 Byte) → **nicht sinnvoll**. Für 1 bis 7 reicht 1 Byte, das spart bei 5 Millionen Datensätzen 15 MB.

## Alphanumerische Codes

### Auftrag 1

Nein, die Umlaute sind nicht korrekt dargestellt.

<img width="566" height="168" alt="image" src="https://github.com/user-attachments/assets/c5fd5b9e-488d-467b-9149-74b21f021050" />

### Auftrag 2

Ja, die Umlaute sind korrekt dargestellt.

<img width="590" height="178" alt="image" src="https://github.com/user-attachments/assets/b8772660-7355-47bf-a82f-bb30e5c89cc8" />

Der HTML-Code:

<img width="664" height="284" alt="image" src="https://github.com/user-attachments/assets/52f938b4-2f2e-4b01-a17c-21fdb89f8312" />
<img width="604" height="266" alt="image" src="https://github.com/user-attachments/assets/e3cefda9-50f5-4f32-8754-5203a367f3e6" />
