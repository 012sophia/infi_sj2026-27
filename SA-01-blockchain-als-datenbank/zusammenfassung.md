# Zusammenfassung: SA-01 — Blockchain als Datenbank

**Klasse:** 3ahwii · **Fach:** INFI  
**Quelle:** Lektion SA-01 (lesson.html + aufgabe.md)

---

## 1. Grundidee

Jede bisherige Datenbank hat einen Administrator, der `UPDATE` und `DELETE` ausführen kann, ohne dass es auffällt. Bei einem Kassenbuch, Grundbuch oder der Lieferkette von Medikamenten ist das ein Problem, weil jede Prüfung nur so viel wert ist wie die Instanz, die sie durchführt.

Eine Blockchain ist eine Datenbank, in der **niemand** heimlich eine Zeile ändern kann — nicht einmal der Betreiber mit direktem Datenbankzugriff. Jede Änderung verrät sich selbst.

---

## 2. Struktur und Tabellen

Die Blockchain besteht aus zwei Tabellen:

| Tabelle | Felder | Bedeutung |
|---------|--------|-----------|
| `block` | `idx`, `zeit`, `prev_hash`, `merkle_root`, `nonce`, `hash` | Ein Block der Kette |
| `tx` | `block_idx`, `position`, `von`, `an`, `betrag` | Transaktionen innerhalb eines Blocks |

- `prev_hash` verweist auf den Hash des Vorgängerblocks.
- `merkle_root` fasst alle Transaktionen des Blocks zusammen.
- Es gibt im Protokoll **kein** `UPDATE` und **kein** `DELETE`.
- Korrekturen laufen wie in der Buchhaltung: als **Gegenbuchung** (zweite Transaktion, die den Fehler ausgleicht), nicht durch Überschreiben.
- Der Kontostand wird **nicht gespeichert, sondern berechnet**: `SELECT sum(betrag) FROM tx WHERE an = 'anna'`.

---

## 3. Die vier Bausteine

### Baustein 1 — Hashfunktion (SHA-256)
- Mappt beliebigen Text auf 256 Bit.
- **Deterministisch:** gleicher Text ergibt immer denselben Hash.
- **Lawinenartig:** ein geändertes Zeichen ändert etwa die Hälfte aller Bits.
- **Einwegig:** aus dem Hash lässt sich der Text nicht zurückrechnen.

### Baustein 2 — Merkle-Baum
- Transaktionen werden paarweise gehasht, bis eine einzige Wurzel übrig bleibt (`merkle_root`).
- Bei ungerader Anzahl wird das letzte Blatt mit sich selbst gepaart.
- Eine einzige geänderte Transaktion ändert die Wurzel.
- Einschlussbeweis benötigt nur `log₂(n)` Hashes.

### Baustein 3 — Proof of Work
- Block-Hash entsteht aus Index, Zeit, Vorgänger-Hash, Merkle-Wurzel und Nonce.
- Mining: Nonce hochzählen, bis der Hash mit `d` Hex-Nullen beginnt.
- Erwartete Versuche: `16^d`.
  - Schwierigkeit 3 → 4.096 Versuche
  - Schwierigkeit 4 → 65.536 Versuche
  - Schwierigkeit 6 → 16.777.216 Versuche
- Schwierigkeit ist eine Absprache, kein Naturgesetz.
- Proof of Work beweist nur aufgewendete Rechenarbeit, keine Nützlichkeit.

### Baustein 4 — Signaturen
- Transaktion wird mit dem **privaten Schlüssel** signiert.
- Jeder Knoten prüft mit dem **öffentlichen Schlüssel**.
- „Not your keys, not your coins“: Wer die Schlüssel verwahrt, kann über die Coins verfügen.

---

## 4. Unterschiede zu relationalen Datenbanken

| Merkmal | Relationale Datenbank | Blockchain |
|---------|----------------------|------------|
| Änderungen | `UPDATE`, `DELETE` möglich | Nur Anhängen (`append-only`) |
| Korrekturen | Überschreiben / Löschen | Gegenbuchung (neue Transaktion) |
| Kontostand | Gespeicherte Spalte | Berechnet aus den Buchungen |
| Kontrolle | Ein Administrator / Betreiber | Kein maßgeblicher Knoten; Replikation mit Prüfpflicht |
| Prüfung | Vertrauen in den Betreiber | Jeder Teilnehmer prüft selbst |

Ein **Replikat** ist keine Sicherung (Backup), sondern wird laufend gegen die Kette geprüft und bei Abweichung verworfen.

---

## 5. Konsens

Ohne Administrator braucht die Kette eine Regel, welcher Stand gilt:

- **Die längste (schwerste) Kette gewinnt** — verglichen wird die aufgewendete Arbeit, nicht die Anzahl der Blöcke.
- Neue Blöcke verbreiten sich über **Peer-to-Peer** (Gossip).
- Es entstehen **Forks**: Zwei Miner finden fast gleichzeitig einen Block. Der verlierende Block wird **verwaist** (orphan), seine Transaktionen gelten als unbestätigt.
- **Bestätigungen:** Eine Transaktion ist umso sicherer, je mehr Blöcke danach gebaut wurden. Nach sechs Blöcken gilt sie als praktisch unumkehrbar.
- **Sybil-Angriff:** Viele billige Knoten sind kostenlos. Deshalb zählt nicht die Zahl der Knoten, sondern Arbeit (Proof of Work) oder gebundenes Kapital (Proof of Stake / Slashing).
