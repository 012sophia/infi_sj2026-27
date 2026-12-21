# Probentest: SA-01 Blockchain als Datenbank

**Klasse:** 3ahwii · **Fach:** INFI  
**Datum:** [Datum] · **Zeit:** 25 Minuten · **Punkte:** 75

## Hinweise

- Bei jeder Multiple-Choice-Frage sind **mehrere Aussagen richtig** — meistens drei von vier, manchmal zwei. Kreuze alle zutreffenden Aussagen an.
- Falsch angekreuzte Aussagen kosten Punkte, korrekt leer gelassene Aussagen bringen Punkte. Raten zahlt sich also nicht aus.
- Hältst du eine Frage für mehrdeutig, setze ein `-` daneben und schreibe in einem Satz dazu, warum.
- Erlaubte Hilfsmittel: keine.

---

## Teil A — Multiple Choice (15 Fragen × 4 Punkte = 60 Punkte)

### 1. Die Einstiegsfrage

Welche Aussagen über das Problem gewöhnlicher Datenbanken sind richtig?

a) Eine gewöhnliche Datenbank hat einen Administrator, der `UPDATE` und `DELETE` ausführen kann.  
b) Änderungen durch den Administrator fallen in einer gewöhnlichen Datenbank immer sofort auf.  
c) Bei einem Kassenbuch oder Grundbuch ist das Problem, dass jede Prüfung nur so viel wert ist wie die Instanz, die sie durchführt.  
d) Eine gewöhnliche Datenbank schützt sich selbst durch Hashes vor heimlichen Änderungen.

### 2. Die Blockchain als selbstverräterische Kette

Welche Aussagen treffen zu?

a) In einer Blockchain kann niemand heimlich eine Zeile ändern — auch nicht der Betreiber.  
b) Eine Blockchain funktioniert nur, wenn allen Teilnehmern der Betreiber vertraut wird.  
c) Jede Änderung in einer Blockchain verrät sich selbst.  
d) Eine Blockchain benötigt einen zentralen Server, der als vertrauenswürdige Instanz dient.

### 3. Die Tabellenstruktur

Welche Aussagen über die Tabellen `block` und `tx` sind richtig?

a) Die Tabelle `block` enthält die Felder `idx`, `zeit`, `prev_hash`, `merkle_root`, `nonce`, `hash`.  
b) Die Tabelle `tx` enthält die Felder `block_idx`, `position`, `von`, `an`, `betrag`.  
c) In einer Blockchain-Tabelle gibt es reguläre `UPDATE`- und `DELETE`-Befehle.  
d) `prev_hash` verweist auf den Hash des Vorgängerblocks.

### 4. Kein UPDATE und kein DELETE

Welche Aussagen sind richtig?

a) Eine Blockchain ist eine nur anhängende Tabelle (`append-only`).  
b) Korrekturen werden in einer Blockchain durch Überschreiben der fehlerhaften Zeile vorgenommen.  
c) Korrekturen laufen als Gegenbuchung — eine zweite Transaktion gleicht den Fehler aus.  
d) Eine gelöschte Transaktion hinterlässt eine Lücke, die niemand mehr prüfen könnte.

### 5. Kontostand berechnen statt speichern

Welche Aussagen sind richtig?

a) Der Kontostand wird in einer eigenen Spalte der Kontentabelle gespeichert.  
b) Der Kontostand ergibt sich aus `SELECT sum(betrag) FROM tx WHERE an = 'anna'`.  
c) Eine gespeicherte Kontostandsspalte müsste bei jeder Buchung geändert werden.  
d) Die Blockchain vermeidet gespeicherte Zustände zugunsten berechneter Salden.

### 6. Hashfunktion (SHA-256)

Welche Aussagen über die Hashfunktion sind richtig?

a) Ein Hash ist deterministisch: gleicher Text ergibt immer denselben Hash.  
b) Ein Hash ist einwegig: aus dem Hash lässt sich der ursprüngliche Text nicht zurückrechnen.  
c) Ein kleiner Änderung im Text verändert nur ein einziges Bit im Hash.  
d) Die Lawinenartigkeit bedeutet, dass ein geändertes Zeichen etwa die Hälfte aller Bits ändert.

### 7. Merkle-Baum

Welche Aussagen über die Merkle-Wurzel sind richtig?

a) Die Merkle-Wurzel fasst alle Transaktionen eines Blocks in einem einzelnen Hash zusammen.  
b) Eine einzige geänderte Transaktion ändert die Merkle-Wurzel nicht.  
c) Ein Einschlussbeweis benötigt nur `log₂(n)` Hashes.  
d) Bei ungerader Anzahl von Transaktionen wird das letzte Blatt mit sich selbst gepaart.

### 8. Proof of Work

Welche Aussagen über Proof of Work sind richtig?

a) Mining bedeutet, die Nonce hochzuzählen, bis der Hash mit einer vereinbarten Anzahl Hex-Nullen beginnt.  
b) Bei Schwierigkeit 3 werden im Mittel 4.096 Versuche erwartet.  
c) Proof of Work beweist, dass die gespeicherten Daten wahr sind.  
d) Die Schwierigkeit ist eine Absprache im Netzwerk, kein Naturgesetz.

### 9. Signaturen

Welche Aussagen über digitale Signaturen in einer Blockchain sind richtig?

a) Eine Transaktion wird mit dem privaten Schlüssel signiert.  
b) Jeder Knoten prüft die Signatur mit dem öffentlichen Schlüssel.  
c) Der private Schlüssel verlässt das Gerät seines Besitzers nie.  
d) „Not your keys, not your coins“ bedeutet, dass die Kette über den Verlust von Schlüsseln entscheidet.

### 10. Unterschiede zu relationalen Datenbanken

Welche Aussagen sind richtig?

a) Eine relationale Datenbank erlaubt `UPDATE` und `DELETE`; eine Blockchain nicht.  
b) In einer Blockchain werden Korrekturen durch Gegenbuchungen vorgenommen.  
c) Der Kontostand in einer Blockchain wird in einer festen Spalte gespeichert.  
d) Eine Blockchain hat keinen maßgeblichen Knoten, sondern Replikation mit Prüfpflicht.

### 11. Replikat vs. Backup

Welche Aussagen sind richtig?

a) Ein Replikat wird laufend gegen die Kette geprüft und bei Abweichung verworfen.  
b) Ein Backup ersetzt Daten, wenn sie verloren gehen; ein Replikat wird bei Abweichung verworfen.  
c) Ein Replikat dient dem laufenden Betrieb, nicht der Rettung nach einem Datenverlust.  
d) Ein Replikat ist schreibgeschützt und nur lesbar.

### 12. Konsensregel

Welche Aussagen über den Konsens in einer Blockchain sind richtig?

a) Die längste (schwerste) Kette gewinnt.  
b) Entscheidend ist die Anzahl der Knoten, die eine Kette unterstützen.  
c) Neue Blöcke verbreiten sich über ein Peer-to-Peer-Netzwerk (Gossip).  
d) Es gibt eine zentrale Instanz, die eine Kette für gültig erklärt.

### 13. Forks und verwaiste Blöcke

Welche Aussagen sind richtig?

a) Ein Fork entsteht, wenn zwei Miner fast gleichzeitig einen Block finden.  
b) Der verlierende Block wird aus der Datenbank gelöscht.  
c) Ein verwaister Block (orphan) hat Transaktionen, die als unbestätigt gelten.  
d) Ein Fork beweist, dass das Netzwerk kompromittiert ist.

### 14. Sybil-Angriff

Welche Aussagen über Sybil-Angriffe sind richtig?

a) Eine Identität im Netzwerk kostet nichts; eine Abstimmung nach Köpfen ist sofort kaufbar.  
b) Ein Angreifer kann beliebig viele Knoten starten und hätte nach Köpfen die Mehrheit.  
c) Deshalb zählt nicht die Zahl der Knoten, sondern Arbeit oder gebundenes Kapital.  
d) Ein Sybil-Angriff kann nur durch eine zentrale Anmeldung verhindert werden.

### 15. Bestätigungen und Finalität

Welche Aussagen sind richtig?

a) Eine Transaktion ist umso sicherer, je mehr Blöcke danach gebaut wurden.  
b) Nach sechs Blöcken gilt eine Transaktion als mathematisch unumkehrbar.  
c) Finalität ist bei Bitcoin wahrscheinlich, nicht absolut.  
d) Bestätigungen schützen vor einem 51-%-Angriff ohne weitere Kosten.

---

## Teil B — Übertragung auf die Praxis (1 Frage × 15 Punkte = 15 Punkte)

### 16. Das „Testprogramm" im Bewerbungsgespräch

Du bist im Praktikum. Während eines Bewerbungsgesprächs für eine andere Firma schickt dir dein Gegenüber ein Programm und bittet dich, es herunterzuladen und auf deinem Arbeitslaptop auszuführen, um deine Fähigkeiten zu zeigen.

Beschreibe, wie du reagierst, und nenne **drei** Sicherheitsregeln, die du aus der Lektion SA-01 dafür mitnimmst.

---

## Lösungen

### Teil A — Lösungen mit Begründung

**1. Die Einstiegsfrage**
Richtig: **a, c**
- a richtig: Der Administrator ist der unsichtbare Gast mit `UPDATE`/`DELETE`-Rechten.
- b falsch: Änderungen fallen nicht unbedingt auf, besonders wenn das Protokoll abgeschaltet ist.
- c richtig: Jede Prüfung ist nur so viel wert wie die prüfende Instanz.
- d falsch: Gewöhnliche Datenbanken schützen sich nicht durch Hashes vor heimlichen Änderungen.

**2. Die Blockchain als selbstverräterische Kette**
Richtig: **a, c**
- a richtig: Niemand kann heimlich eine Zeile ändern.
- b falsch: Vertrauen in den Betreiber ist gerade nicht nötig.
- c richtig: Jede Änderung verrät sich selbst.
- d falsch: Es gibt keinen zentralen Server; das ist der Kern der Dezentralisierung.

**3. Die Tabellenstruktur**
Richtig: **a, b, d**
- a und b richtig: Die Felddefinitionen stammen direkt aus dem SQL-Schema in der Lektion.
- c falsch: Es gibt kein `UPDATE` und kein `DELETE`.
- d richtig: `prev_hash` verweist auf den Vorgänger-Hash.

**4. Kein UPDATE und kein DELETE**
Richtig: **a, c, d**
- a richtig: `append-only`, neue Zeilen kommen hinten dazu.
- b falsch: Überschreiben ist ein `UPDATE`, das das Protokoll ausschließt.
- c richtig: Gegenbuchung gleicht den Fehler aus, beide bleiben sichtbar.
- d richtig: Eine gelöschte Zeile wäre eine undurchprüfbare Lücke.

**5. Kontostand berechnen statt speichern**
Richtig: **b, c, d**
- a falsch: Es gibt keine gespeicherte Kontostandsspalte.
- b richtig: Saldo wird als `SUM` über die Buchungen berechnet.
- c richtig: Eine gespeicherte Spalte müsste bei jeder Buchung aktualisiert werden.
- d richtig: Die Blockchain speichert Ereignisse, nicht Zustände.

**6. Hashfunktion (SHA-256)**
Richtig: **a, b, d**
- a und b richtig: Deterministisch und einwegig.
- c falsch: Eine kleine Änderung verändert etwa die Hälfte aller Bits (Lawinenartigkeit), nicht nur ein Bit.
- d richtig: Die Lawinenartigkeit beschreibt die starke Änderung der Bits bei minimaler Eingabeänderung.

**7. Merkle-Baum**
Richtig: **a, c, d**
- a richtig: Die Wurzel fasst alle Transaktions-Hashes zusammen.
- b falsch: Eine geänderte Transaktion ändert die Wurzel.
- c richtig: Einschlussbeweis mit `log₂(n)` Hashes.
- d richtig: Ungerade Anzahl → letztes Blatt doppelt.

**8. Proof of Work**
Richtig: **a, b, d**
- a und b richtig: Nonce-Suche, 4.096 Versuche bei Schwierigkeit 3.
- c falsch: Proof of Work beweist nur aufgewendete Arbeit, nicht die Wahrheit der Daten.
- d richtig: Schwierigkeit ist eine Absprache, passt sich an (z. B. Bitcoin alle 2016 Blöcke).

**9. Signaturen**
Richtig: **a, b, c**
- a, b, c richtig: Signatur mit privatem Schlüssel, Prüfung mit öffentlichem, Schlüssel verlässt Gerät nie.
- d falsch: „Not your keys, not your coins“ bezieht sich auf die Verwahrung durch den Nutzer/Börse, nicht auf die Kette selbst.

**10. Unterschiede zu relationalen Datenbanken**
Richtig: **a, b, d**
- a, b, d richtig: Kein `UPDATE`/`DELETE`, Gegenbuchungen, kein maßgeblicher Knoten.
- c falsch: Kontostand wird berechnet, nicht gespeichert.

**11. Replikat vs. Backup**
Richtig: **a, b, c**
- a, b, c richtig: Prüfpflicht, Betrieb statt Rettung, bei Abweichung verworfen.
- d falsch: Replikate sind schreibbar und nehmen neue Blöcke an.

**12. Konsensregel**
Richtig: **a, c**
- a richtig: Die schwerste/längste Kette gewinnt, verglichen wird die Arbeit.
- b falsch: Knotenzahl ist manipulierbar (Sybil).
- c richtig: Verbreitung über P2P/Gossip.
- d falsch: Keine zentrale Instanz.

**13. Forks und verwaiste Blöcke**
Richtig: **a, c**
- a und c richtig: Fork durch gleichzeitiges Finden, verwaister Block mit unbestätigten Transaktionen.
- b falsch: Gelöscht wird nichts, der Block bleibt als Seitenzweig sichtbar.
- d falsch: Forks sind normaler Betriebszustand, kein Kompromiss.

**14. Sybil-Angriff**
Richtig: **a, b, c**
- a, b, c richtig: Kostenlose Identitäten, viele Knoten, Arbeit/Stake statt Knotenzahl.
- d falsch: Zentrale Anmeldung widerspricht dem Konzept und ist nicht die Lösung.

**15. Bestätigungen und Finalität**
Richtig: **a, c**
- a und c richtig: Mehr Blöcke = sicherer, Finalität ist wahrscheinlich nicht absolut.
- b falsch: Nicht mathematisch unumkehrbar.
- d falsch: Bestätigungen schützen nicht automatisch vor einem 51-%-Angriff.

### Teil B — Musterlösung (15 Punkte)

**Reaktion:** Ich verweigere es, das Programm auf meinem Arbeitslaptop herunterzuladen und auszuführen. Es könnte Schadsoftware enthalten, die das Netzwerk, meine Daten oder die der Firma gefährdet. Stattdessen würde ich das Programm erst in einer isolierten Testumgebung prüfen oder das Angebot ablehnen.

**Drei Sicherheitsregeln (je 5 Punkte):**
1. Fremde Software aus einem Bewerbungsgespräch nicht ungefragt auf dem Arbeitsgerät ausführen. (Direkte Übertragung aus Beispiel 5 der Lektion: Job-Plattform-Kontakt, angebliches Bewerbungsprogramm.)
2. Nicht eine einzige Person uneingeschränkten Zugriff auf viel Geld oder kritische Systeme geben; mehrfache Autorisierung durch mehrere Personen erforderlich. (Übertragung aus Kernversagen: eine Person mit weitreichenden Rechten ohne zweite Freigabe.)
3. Links und Skripte nicht ungeprüft von fremden Quellen laden; vor dem Ausführen fremder Software prüfen, ob sie Dateien verändert oder Daten überträgt. (Übertragung aus Gegenmaßnahmen: ungeprüfte CDN-Skripte, bezahlte Suchanzeigen, manipulierte Installer.)

Alternativ akzeptiert werden andere drei Regeln, die direkt aus den Inhalten der Lektion SA-01 (Hashes, Merkle, PoW, Konsens, Angriffe, Verwahrung) abgeleitet und begründet sind.
