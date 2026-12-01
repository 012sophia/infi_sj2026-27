# Aufgabe — SA-01: Blockchain als Datenbank

**Mitarbeit:** Die drei Beispiele sind Teil deiner Mitarbeitsnote. Beispiel 1
ist die Kernübung, Beispiel 2 ein Selbsttest, Beispiel 3 der Transfer auf eine
neue Situation. Abgabe nach Vorgabe deiner Lehrperson.

---

## Beispiel 1: Eine Kette Block für Block prüfen

Diese Kette liegt in einer Datenbank (Hashes gekürzt, Nonces erfunden):

| idx | prev_hash | merkle_root | nonce | hash     |
| --- | --------- | ----------- | ----- | -------- |
| 0   | `000…000` | `a41f…`     | 9812  | `000945…` |
| 1   | `000945…` | `7c02…`     | 856   | `0001b6…` |
| 2   | `0001b6…` | `e9d3…`     | 4791  | `0006a0…` |
| 3   | `0001b6…` | `51aa…`     | 2205  | `000d45…` |

**a)** Prüfe die Verweise: Welcher Block ist defekt, und woran genau sieht man
das ohne jedes Vorwissen über Kryptografie? Formuliere die Prüfregel in einem
Satz.
-Block 3 ist defekt,es steht als prev_hash 0001b6... aber das ist der Hash von Block 1, obwohl Block 3 auf Block 2 verweisen muss, also müsste es 0006a0 lauten.
-Prüfregel: Der Wert prev_hash eines Blocks muss genau mit dem hash des unmittelbar vorhergehenden Blocks übereinstimmen.

**b)** Jemand korrigiert `prev_hash` in Block 3 auf den richtigen Wert. Welche
zwei weiteren Felder dieses Blocks müssen danach neu berechnet werden, und
warum folgt daraus, dass auch Block 2 nicht mehr passt? Zeichne die
Abhängigkeitskette als Pfeile.
-Nach der Änderung von prev_hash werden nonce und hash von Block 3 neu berechnet, weil sich der gesamte Block- Inhalt sich ändert. Block 2 passt danach weiterhin, denn Block 2 zeigt nicht auf Block 3, sondern auf Block 1. Sein Hash bleibt unverändert. 
-Abhängigkeitskette:
neuer prev_hash von Block 3 → neue nonce von Block 3 → neuer hash von Block 3

**c)** In einer relationalen Tabelle ändert ein `UPDATE` genau eine Zeile.
Erkläre in zwei bis drei Sätzen, warum in dieser Kette ein `UPDATE` auf
`betrag` in `tx` **nie** eine lokale Angelegenheit bleibt.
- Ändert den Betrag einer einzelnen Transaktion, wodurch sich auch dessen Merkle-Blatt und damit die Merkle-Wurzel des betroffenen Blocks ändern. Dadurch passt der bisherige Block-Hash nicht mehr, und anschließend stimmt der prev_hash des nächsten Blocks nicht mehr mit dem neuen Hash überein. Weil jeder Folgeblock den vorherigen Hash enthält, muss theorethisch die ganze restliche Tabelle geändert werden.
---

## Beispiel 2: Selbsttest im WÜ-Format

Vier Aussagen zur Blockchain als Datenbank. Kreuze **alle** zutreffenden an —
es können null bis vier sein.

| # | Aussage |
| - | ------- |
|x A | Eine Blockchain ist eine append-only Datenbank: Zeilen werden angehängt, nicht geändert. |
| B | Ein Block-Hash sichert die Transaktionsdaten, weil im Hash die Beträge im Klartext stehen. |
| xC | Die Merkle-Wurzel eines Blocks ändert sich, sobald ein einziger Betrag im Block geändert wird. |
| D | Ein 51-%-Angreifer muss nur einen Block neu minen, danach ist die Kette wieder gültig. |

**Musterlösung:** A und C sind richtig.

- **A richtig:** Die Kette wächst durch neue Blöcke; es gibt kein legitimes
  `UPDATE`/`DELETE`, nur ein Anhängen.
- **B falsch:** Im Hash stehen keine Beträge, sondern eine Prüfsumme über den
  Block-Header. Genau deshalb ist er eine Prüfsumme und kein Datenspeicher.
- **C richtig:** Die Wurzel wird aus allen Transaktions-Hashes gebildet; ein
  geänderter Betrag ändert sein Blatt und damit die Wurzel.
- **D falsch:** Der Folgeblock verweist auf den alten Hash. Wer einen Block
  ändert, muss ihn **und alle folgenden** neu minen — und dabei gegen die
  längste Kette der anderen antreten.

---

## Beispiel 3: Transfer — Blockchain oder relationale Datenbank?

Ein Sportverein will seine Mitgliedsbeiträge, Bankverbindungen und
Trainingsanwesenheit verwalten — 4.000 Mitglieder, ein Büro, eine
Steuerberaterin. Ein Logistikverband will dagegen belegen, dass eine
Kühlkette lückenlos eingehalten wurde — beteiligt sind 40 Speditionen, die
einander nicht trauen.

**a)** Entscheide für **beide** Fälle begründet: relationale Datenbank oder
Blockchain? Nenne je zwei Kriterien (z. B. Schreibrechte, Löschpflicht,
Konfliktparteien, Datenmenge) und begründe damit deine Wahl.
-relationale Datenbank mit klaren Schreibrechten reicht, weil sich der Verein und Str.beraterin auf die Datenpflege verständigen können. Man es gibt Lösch- und Änderungspflicht, wegen zb einem Auszug oder falschen Mitgliedsangaben.
-Blockchain, weil die Speditionen sich nicht einander vertrauen und gemeinsam prüfbare Nachweise benötigen. Mit Blockchain ist die Historie der Kühlkettenmessungen unveränderlich, dezentral überprüfbar, wobei kein einzelner Verbandsteilnehmer unbemerkt Einträge ändern kann. 

**b)** Im zweiten Fall schlägt jemand vor, die Temperaturmessungen „direkt
on-chain" zu speichern. Nenne das Kernproblem dieses Vorschlags (Stichwort:
Herkunft der Daten) und eine Alternative, die die Unveränderlichkeit trotzdem
nutzt.
-Das Problem ist: Die Blockchain kann nicht erkennen, ob die Temperaturmessung wirklich stimmt. Wenn ein Messgerät falsche oder manipulierte Werte liefert, werden diese Werte dort trotzdem als Nachweis gespeichert.
-Eine bessere Lösung wäre die Messwerte in einer normalen Datenbank zu speichern und in der Blockchain nur einen Prüfwert für jeden Datensatz abzulegen. So kann man die Werte später prüfen, ohne alle Messdaten direkt in der Blockchain abzulegen.

**c)** Ein Angreifer kontrolliert 30 % der Rechenleistung. Erkläre, warum eine
Transaktion mit sechs Bestätigungen für ihn praktisch unumkehrbar ist — und
welche Bedingung sich ändert, wenn er 51 % erreicht.
-Da kannd er Angreifer eine alternative Kette nur selten schneller bauen als alle anderen Teilnehmer.  Nach sechs darauf folgenden Blöcken wird die ursprüngliche Transaktion als sehr sicher bestätigt, weil eine andere Kette dafür deutlich unwahrscheinlicher ist.
-Änderung: Der Angreifer kann über die Mehrheit der Rechenleistung verfügen und damit eine längere alternative Kette erzeugen. Dann könnte er die Originalkette zeitweise ersetzen und eine schon bestätigte Transaktion rückgängig machen.
---

## Hinweise zur Abgabe

- Antworten in ganzen Sätzen, Fachbegriffe aus dem Glossar verwenden.
- Zu Beispiel 1 gehört eine gezeichnete oder getippte Pfeilkette.
- Wer Code zeigen will: `deno task demo` im
  [Beispielprojekt](../../Beispielprojekte/sa-01-blockchain-als-datenbank/)
  ausführen und die Ausgabe zu Beispiel 1c mitbringen.
