## Erledigt — Wartung (2026-12-11)
- [x] Repository Keepalive für Gmail Finance Sync: tägliche Prüfung, automatischer Marker-Commit nach 50 Tagen ohne Commit und Probelauf bei Workflow-Änderungen.

## Erledigt — v1.12.0 (2026-10-18)
- [x] Bon-Kategorien: Gmail-Lernregeln, dauerhafte manuelle Korrekturen,
  sichtbare Speicherfehler, tolerante Normalisierung und sieben Ergänzungen.
- [x] Bestandsbereinigung mit Vorschau unter Einstellungen → Bon-Kategorien prüfen.
- [ ] Nach Deployment: Vorschau mit echten Daten prüfen und gewünschte Bereinigung speichern.

# TODO — Finance Dashboard

## Roadmap (offen)

### 🔴 Zeitkritisch
- [ ] **Tesla-Rechnungen neu importieren (bis ca. 13.08.)** — Die drei am 15.07. importierten Tesla-Rechnungen stehen mit Netto- statt Bruttobeträgen in Firestore: `pdf_9cfcd5b3c4ba63fa61ff` (17,67 → 21,20), `pdf_d3dfcb638e5ad876ab78` (19,16), `pdf_a166f7fd0e4bd4de4b3b` (18,84). Workflow **Delete Firestore Docs** mit diesen IDs laufen lassen (erst Dry Run), danach **Gmail Finance Sync** manuell auslösen — der liest sie mit dem v1.9.6-Prompt korrekt neu ein und der Auto-Link greift. Achtung: Die Mails vom 14.07. fallen ca. am **13.08.** aus dem 30-Tage-IMAP-Fenster; danach wäre die Buchung nach dem Löschen weg.

- [ ] **VERBUND-Rechnungen neu importieren (wegen `debitDate`, nicht wegen des Betrags)** — Korrektur zur früheren Annahme: 74,18 € und 85,37 € sind bereits **brutto**, die Extraktion war korrekt. Unverknüpft bleiben sie, weil VERBUND am 07.07. ausstellt und erst am **02.08.** abbucht (26 Tage > `DATE_MAX_DAYS`). Seit v1.10.0 matcht der Matcher gegen das Abbuchungsdatum — das steht aber nur in neu importierten Docs. Also `pdf_8aad2bb3acc206c6a281` (Mail 09.07., **bis ca. 08.08.**) und `pdf_44f872e2749a24cbe070` (Mail 10.07., **bis ca. 09.08.**) löschen + Sync. Zweite Voraussetzung: Der Kontoauszug mit der Buchung vom 02.08. muss importiert sein, sonst gibt es keinen Kandidaten. Ältere VERBUND-Docs (Mails 14./15.06.) liegen **außerhalb** des 30-Tage-Fensters — dort erst die Original-Mail nochmal an `manuel.rechnungen@gmail.com` weiterleiten, dann löschen + Sync.

### 🟢 Klein (≤30 min)
- [ ] **Spar/Eurospar-Prompt prüfen** — Im Workflow-Lauf vom 2026-05-23 sind ~13 PDFs der Form `264200041…` an OpenAI *und* Anthropic gescheitert. Mit dem Logging-Fix aus v1.6.0 sehen wir beim nächsten Run das Response-Snippet — vermutlich Markdown-Codeblock oder Erklärungstext. Prompt entsprechend nachschärfen oder Regex in `_parse_ai_response` flexibler machen.
- [ ] **Image-only PDFs (z.B. Denzel Reifen)** — `pdfplumber.extract_text()` liefert leer für gescannte PDFs, der AI-Call wird übersprungen. Optionen: OCR-Layer (z.B. `pytesseract`) oder Routing auf die Vision-API wenn kein Text gefunden wird.

### 🟡 Mittel (1–2 h)
- [ ] **R5** `aiProvider.js`-Abstraktion (D1 aus Code Review) — `bonAnalyzer.js` hat 4 fast-identische Fetch-Funktionen (Anthropic Image / PDF, OpenAI Image / PDF). Gemeinsame `callAI(provider, modality, prompt, payload)` reduziert Drift-Risiko.

### 🟠 Größer (Halb-/Ganztag, optional)
- [ ] Erste-Bank-Parser (siehe Phase 5 weiter unten) — du hast 2 Erste-Bank-Konten als Defaults, kannst sie aber nicht importieren. CSV-Export wenn verfügbar einfacher als PDF.
- [ ] Budget-Funktion — Limit pro Kategorie ("Restaurant: €200/Monat"), Warnung bei Überschreitung, Progress-Bar im Dashboard.
- [ ] Firestore-Export als JSON — Backup-Funktion im Settings, Datensicherheit.

### 🔵 Architektonisch (für die Drift-Fans)
- [ ] `CARD_MERCHANTS` + `RECURRING_RULES` als geteilte JSON-Datei — gleiches Pattern wie `analyze-bon.md`. `data/merchants.json` + `data/recurring.json`. Letzte Drift-Quellen eliminieren. Mittlerer JS-Refactor (~1 h).

---

## Erledigt (v1.11.0, 2026-08-15) — Bon-Datum aus der Zukunft

- [x] **EDEKA-Bon vom 15.08. wurde als 16.08. erkannt** — `date` kam ungeprüft aus der KI-Antwort; der Prompt erklärte nur das *Format*, nicht wo das Datum auf einem Kassenbon steht (Fußzeile neben Uhrzeit + Belegnummern) und dass es nie in der Zukunft liegen kann. Jetzt: Prompt-Regeln für die Fußzeile, „Heutiges Datum" als Anker in jeder Anfrage, `normalizeBonDate()` markiert Zukunftsdaten als `dateSuspect`, `_future_date_correction()` korrigiert im Importer deterministisch aus dem Rohtext. `debitDate` bleibt ausgenommen.
- [x] **Kaufdatum im Concierge editierbar** — war das einzige KI-Feld ohne Korrekturmöglichkeit; ein verschobenes Datum ließ den Bon dauerhaft aus `DATE_MAX_DAYS` fallen.

## Erledigt (v1.10.0, 2026-08-05) — Abbuchungsdatum + Ladestrom-Kategorie

- [x] **VERBUND-Buchung unverknüpft trotz korrektem Betrag** — Rechnungsdatum 07.07., Abbuchung 02.08. = 26 Tage, `DATE_MAX_DAYS` ist 7. Neues Feld `debitDate`; `findMatch()` misst gegen beide Daten (`_bestDateDistance()`) und nimmt das nähere. Gegen den echten Beleg: vorher kein Match, jetzt 100 Punkte.
- [x] **Ladestrom-Kategorie vereinheitlicht** — Drei Tesla-Rechnungen hatten zwei verschiedene Kategorien. Laden → `Mobilität / Auto` (Pendant zum Tanken), `Energie / Strom` bleibt Haushaltsstrom. `CHARGING_KEYWORDS_RE` + Prompt-Hinweis.

## Erledigt (v1.9.6, 2026-08-05) — Netto/Brutto-Falle bei Rechnungen

- [x] **Tesla-Buchung 13.07. wurde nicht verknüpft** — Importer speicherte 17,67 € (netto) statt 21,20 € (brutto); die 3,53 € Differenz sprengen den 2-€-Hard-Out im Matcher. Ursache war der Bon-Prompt (`total` = „Rechnungssumme der Positionen" + `Σ items == total`), der bei Netto-Layouts das `total` auf die Nettosumme zieht. Prompt liefert jetzt Brutto + neues `vat`-Feld, plus deterministische Korrektur `_gross_total_correction()` im Importer. Cache-Version → `?v=1.9.6`.

## Erledigt (v1.9.4, 2026-07-14) — Token-Limit für lange Bons

- [x] **„kein gültiges JSON" bei langen Bons** — Antwort brach wegen `max_tokens: 2000` mittendrin ab (18+ Positionen + Sonnet-thinking-Block). Neue Konstante `_BON_MAX_TOKENS = 8000` für beide Anthropic-Pfade. Cache-Version → `?v=1.9.4`.

## Erledigt (v1.9.3, 2026-07-14) — Cache-Busting für ES-Module

- [x] **Alte Module trotz Deploy (iOS Safari)** — Statische Imports erbten die `?t=`-Cache-Bust-Query von `app.js` nicht. Jetzt trägt jeder lokale Import + die Prompt-URL `?v=<version>`, hochgezählt pro Release. Deshalb kam der v1.9.2-Crash-Fix vorher nicht an.

## Erledigt (v1.9.2, 2026-07-14) — Bon-Upload-Crash gefixt

- [x] **`raw.replace`-Crash beim Bon-Upload** — Sonnet stellt oft einen `thinking`-Block vor den Text-Block; `data.content[0].text` war dadurch undefined. Neuer Helper `_anthropicText()` zieht gezielt den Text-Block, `_safeParseObject` gegen leere Antworten abgesichert.

## Erledigt (v1.9.1, 2026-07-14) — Bon-Analyse auf Sonnet

- [x] **Vision-Modell für Bon-Analyse: Haiku → Sonnet** — Dichte McDonald's-Menü-Bons (zwei Preisspalten, 18+ Zeilen, quer fotografiert) wurden von Haiku trotz Prompt-Fixes wiederholt falsch ausgelesen. `bonAnalyzer.js` nutzt jetzt `claude-sonnet-5` (`_ANTHROPIC_BON_MODEL`). Parser bleibt auf Haiku.

## Erledigt (v1.9.0, 2026-07-10) — Bon-Positionen editierbar + Menü-Prompt

- [x] **Positionen im Concierge korrigierbar** — Name + Betrag editierbar, Löschen-Button pro Zeile, „+ Position hinzufügen". Löst KI-Extraktionsfehler manuell auf; Warnung/Aufschlüsselung aktualisieren live.
- [x] **Prompt-Few-Shot für McDonald's-Menü-Bons** — Zwei-Spalten-Regel (EINZEL vs. GESAMT) + konkretes Beispiel gegen doppelt gezählte Menü-Kopfzeilen mit EINZEL-Preis.

## Erledigt (v1.8.9, 2026-07-10) — Bon-Summen-Konsistenz

- [x] **Aufschlüsselung ≠ Rechnungstotal sichtbar gemacht** — Concierge zeigt jetzt eine Warnung, wenn Σ(Einzelposten) vom ausgewiesenen `total` abweicht (≥ 0,01 €). Ursache waren KI-Extraktionsfehler (doppelt gezählte Menü-Kopfzeilen, unvollständiges Pfand) bei Menü-Bons (z.B. McDonald's). Prompt zusätzlich verschärft: Kopfzeilen ohne GESAMT-Betrag nicht doppeln, GESAMT- statt EINZEL-Spalte, jede Pfand-Zeile einzeln, Σ(items) = total.

## Erledigt (v1.7.0, 2026-06-01) — Bon-Key-Eingabe

- [x] **API-Key-Eingabe für Bon-Analyse repariert** — `saveKey()` war undefiniert (`ReferenceError`) und das Eingabefeld fehlte im Concierge-Screen → Claude Vision war nicht nutzbar. Neues Passwort-Feld + Speichern-Button, Persistenz via neuer `fsSaveApiKeys()` nach `household/main/config/apiKeys`, Vorbefüllung beim Login, null-sichere Provider-Handler.

---

## Erledigt (v1.6.0, 2026-05-23) — Maintenance-Sprint

- [x] **Maintenance-Workflow „Delete Firestore Prefixes"** (PR #19, #20) — `delete_firestore_prefixes.yml` + `scripts/delete_firestore_prefixes.js` löschen `pdf_`/`img_`-Docs in 500er-Batches via firebase-admin (ESM).
- [x] **Aufräum-Button + Doku** (PR #21) — Link-Button im Settings-Modal öffnet die Workflow-Run-Seite; README + CLAUDE.md beschreiben Feature und Trigger-Wege.
- [x] **Importer-Dedup vor AI-Call** (PR #23) — `is_duplicate(doc_id)` läuft jetzt am Anfang von `process_pdf`/`process_image`; bei 308 Anhängen im Test-Lauf nur 2 echte AI-Calls statt 308.
- [x] **Secret-Length-Check im Workflow** (PR #23) — Diagnose-Step zeigt die Längen der API-Keys, damit leere Secrets sofort sichtbar sind.
- [x] **AI-Parse-Fehler loggen Provider + Snippet** (PR #24) — `_parse_ai_response` printet bei Parse-Fail Provider-Name + erste 200 Zeichen der Antwort.

---

## Erledigt (v1.5.1 – v1.5.3, 2026-05-22) — Roadmap-Sprint

Quick-Wins + Mid-Size Features aus der Drift-Audit-Session (2026-05-21):

- [x] **R1** CI-Gate für Tests (PR #10) — `.github/workflows/ci.yml` läuft Python (`unittest`) und JS (`node tests/run.node.mjs`) bei jedem PR/Push. 49 Python- + 33 JS-Tests grün.
- [x] **R2** Personal-Config zentralisiert (PR #11) — `js/personalConfig.js` mit `LANDLORD = { vendorPattern, mieteKeywords }`. Helvetia/Rennweg/Hausverwaltung-Logik aus `parser.js` und `categories.js` raus, einmal zentral. Python-Mirror in `gmail_finance_importer.py` mit Sync-Kommentar. 5 zusätzliche Tests in `TestLandlord` (TestPython 49 total).
- [x] **R3** Monatsvergleich-Karte auf Dashboard (PR #13) — `renderMonthlyComparison(txs)` in `app.js`, neue Karte unter "Top Kategorien". Zeigt Top 5 Kategorien mit ▲/▼ Chip + Prozent-Veränderung vs. Vormonat + Vormonats-Betrag. "neu"-Chip für Kategorien ohne Vormonats-Daten. `_prevMonth(ym)` mit Jahreswechsel-Support.
- [x] **R4** Re-Match-Maintenance-Button (PR #12) — `analyzeBonLinks(transactions)` in `matcher.js` re-evaluiert alle Bank-Tx-↔-Bon-Verknüpfungen gegen den aktuellen Matcher. "Bon-Verknüpfungen prüfen"-Card im Konten-Screen mit Chip (gold/grün) + Modal mit Liste verdächtiger Verknüpfungen + "Verdächtige lösen"-Button. 6 zusätzliche Tests in `matcher.test.js`.

---

## Erledigt (v1.5.0, 2026-05-21) — Drift-Audit Browser ↔ Python

Browser (`parser.js`, `bonAnalyzer.js`) und Python (`gmail_finance_importer.py`) waren über die Zeit auseinandergelaufen. Komplett synchronisiert:

- [x] Pfand-Erkennung + 9 fehlende Subkategorien + Naming-Drift + Feldname `subcategory` (PR #5)
- [x] Helvetia-Override im Python-Importer (PR #4)
- [x] Dashboard-Doppelzählung von Gmail-Imports (PR #4)
- [x] Python lädt `prompts/analyze-bon.md` direkt — Single Source of Truth (PR #6)
- [x] `isRecurring`-Flag im Python-Importer — Netflix/Spotify/Allianz etc. (PR #7)
- [x] `CARD_MERCHANTS`-Normalisierung im Python-Importer (PR #8)

## Erledigt (v1.4.0) — Matcher / Parser Bugfix-Sprint

Aus Code Review [`docs/code-review-2026-05-20.md`](docs/code-review-2026-05-20.md):

- [x] **A1** `CARD_MERCHANTS` Reihenfolge fixen — `BILLA PLUS` vor `BILLA` (Patch D)
- [x] **A2** Score-System neu: gewichtete Punkte, Name immer Pflicht-Faktor (Patch A)
- [x] **A3** `nameSimilarity` token-basiert mit Wortgrenze + Normalisierung (Patch B)
- [x] **A4** Exklusivität in `app.js` — verbrauchte Tx-IDs tracken (Patch C)
- [x] **A5** `_dedup` mit voller Description als Key (Patch G)
- [ ] **A6** Manueller Verifikationslauf — 10 Bons des letzten Monats (User-Aufgabe)
- [x] **B1** Debug-Logs hinter `window.DEBUG_PARSER` Flag (Patch F)
- [x] **B2** `RECURRING_RULES.category` aktivieren oder Feld entfernen (Patch I)
- [x] **B3** `originalDescription` bei `SUBSCRIPTION_RULES` bewahren (Patch H)
- [x] **B4** Personen-Config nach `js/owners.js` ausgelagert (Patch E)
- [x] **B5** `parseGenericStatement` regex auf Statement-Body begrenzen (Patch J)
- [ ] **C1** `tests/fixtures/` mit anonymisierten PDF-Texten + erwarteten JSON-Outputs — braucht echte (anonymisierte) PDF-Texte vom User
- [x] **C2** `tests/run.html` — Browser-Testrunner ohne Framework
- [x] **C3** Matcher-Szenarien: 16 Tests in `tests/matcher.test.js`

---

- [x] **Modul-Refactor**: index.html → js/ Module (app, state, parser, bonAnalyzer, matcher, categories, ui)

### PDF Parser — offene Bugs
- [x] **POS 4350 → Billa**: Gelöst via Backward Lookup + Terminal Cache (v=28/29, 2026-04-17)
- [x] **Helvetia AG → Miete** fälschlich als Familientransfer (Zelenina in Adresszeile) — Firmen vor Personennamen prüfen (2026-04-18)
- [x] **Miete-Eingang → Familientransfer**: rawDesc "Miete" + positiver Betrag → Manuel Koblischek erkannt (2026-04-18)
- [x] **Gutschrift → Gehalt/Einnahmen**: "gutschrift" aus guessCategory-Pattern entfernt (2026-04-18)
- [x] **Familientransfer fehlt im AI-Prompt**: Kategorie + Hinweise hinzugefügt (2026-04-18)
      → DANKT-Zeile erscheint durch Y-Sortierung teils als Orphan-Zeile vor dem Header → Backward Lookup
      → Wenn DANKT komplett fehlt (PDF verliert die Zeile bei Seitenumbruch) → Terminal Cache Fallback
- [x] **Gutschrift Olga Forward-Lookup**: BAWAATWWXXX + Name durch Y-Merge mit nächster TX verloren → lines[j..j+3] als Fallback (2026-04-18)
- [x] **Dezember 2025 → 2026**: Jahres-Fallback auf getFullYear() lieferte falsches Jahr; erweiterte Extraktion aus PDF-Header (2026-04-18)

### Concierge / PDF-Rechnungen
- [x] Tesla-Rechnung: subcategory-Feldname-Bug behoben + "Mobilität / Auto" als Subkategorie ergänzt
- [x] Match cent-genau (< 0,015 € Toleranz)
- [x] OpenAI PDF-Support (Text-Extraktion → GPT-4o-mini)
- [x] API Key von Import → Bon-Screen verschoben
- [x] Kamera-Upload TypeError (leerer MIME-Type Android + HEIC iOS) behoben (2026-04-26)
- [x] Pending-Queue: Bons ohne passende Buchung speichern + Auto-Match beim Import (2026-04-26)
- [x] Fehlerfall: KI gibt kein valid JSON zurück → Null-Check + try/catch in parser.js + bonAnalyzer.js (v1.2.9)

---

## Phase 2 — Firebase Integration ✅ (v1.2.0, 2026-04-27)

- [x] Google Auth + E-Mail-Whitelist (`firebaseService.js`)
- [x] Firestore als primärer Datenspeicher (Transaktionen, pendingBons, categoryOverrides)
- [x] ~~localStorage-Migration beim ersten Login~~ — entfernt (v1.2.5), Cleanup beim Login
- [x] API Keys (Anthropic/OpenAI) aus Firestore `config/apiKeys` — Eingabe-Felder entfernt
- [x] Import-History in Firestore (`imports/{id}`)
- [x] Import-Dedup-Check aktiviert (`checkImportExists`) — verhindert Doppelimport (v1.2.3)
- [x] Login-Screen + Logout-Button
- [x] `firebase-config.js` im Repo (öffentlich safe — Security via Firestore Rules + Auth)
- [x] **API Keys in `firebase-config.js`** — Keys laden automatisch nach Login

---

## Phase 3 — Rechnungs-Matching & Einzelpositionen

### 3a — Bon-Upload & Extraktion
- [ ] Kassenbon-Foto (iPhone) oder PDF-Rechnung hochladen
- [ ] Claude Vision extrahiert alle Einzelpositionen (Produkt, Menge, Einzelpreis, Gesamtpreis)
- [ ] Claude weist jeder Position eine Sub-Kategorie zu:
      Milchprodukte · Süßwaren / Naschen · Getränke · Brot & Backwaren ·
      Fleisch & Wurst · Obst & Gemüse · Nudeln & Reis · Aufstriche & Butter ·
      Pfand · Tiefkühl · Hygiene · Putzmittel · Sonstiges
- [ ] Gesamtbetrag + Datum + Händler aus Bon extrahieren

### 3b — Matching Bon ↔ Buchung
- [x] Auto-Matching bei sofort vorhandener Buchung (Betrag ±0,015 €) — lokal in localStorage
- [x] Pending-Queue: Bon speichern wenn keine Buchung → Auto-Match beim nächsten Import (60-Tage-Fenster)
- [x] Manuelle Zuweisung wenn kein Auto-Match möglich ("Als offen speichern" + manuell verknüpfen)
- [x] Status-Anzeige pro Buchung: ✅ Bon / ⚠️ kein Bon in Buchungsliste (v1.2.9)
- [x] Matching via matcher.js (Score Betrag + Datum + Händlername) — Concierge + Auto-Link + Rechnungen (v1.3.0)
- [ ] Basis: receipt-scanner Code aus bestehendem Repo wiederverwenden

### 3c — Sub-Kategorie Dashboard
- [x] Drill-Down: Buchung → Bon → Einzelpositionen — bereits im TX-Modal sichtbar
- [x] Auswertung nach Sub-Kategorien (aktueller Monat) — Dashboard-Karte "Bon-Aufschlüsselung" (v1.2.1, 2026-04-27)
- [x] Subkat-Drill-Down: Tippen auf Subkategorie-Zeile → Modal mit Einzelpositionen (v1.2.5, 2026-04-27)
- [x] Subkat-Overrides: manuelle Änderung wird in Firestore gemerkt + beim nächsten Scan angewendet (v1.2.8, 2026-04-29)
- [ ] Auswertung nach Sub-Kategorien **über Monate** (Trend: "Süßwaren Ø 18,40 € / Monat")
- [ ] Top-Produkte Ranking (was kaufe ich am häufigsten?)
- [x] Filter: nur Buchungen mit / ohne Bon anzeigen — Quick-Chips in Buchungen-Screen (v1.2.9)

---

## Phase 4 — Visualisierung
- [ ] Monatsvergleich-Chart (Balken: Einnahmen vs. Ausgaben)
- [ ] Kategorien-Trend über Monate
- [ ] Jahresübersicht

---

## Phase 5 — Datenquellen & Multi-Konto
- [ ] Finanzguru CSV-Export Import
- [x] Mehrere Konten hinzufügen — Modal mit Name, IBAN, Kürzel, Farbe (v1.2.9)
      → IBAN maskiert anzeigen (AT45 ••••••••• 8821)
      → Bank-Logo je Konto
      → AKTIV-Badge = letzter Import-Zeitstempel
      → Gesamtvermögens-Karte mit Trend-Kurve (alle Konten summiert)
- [x] Account-Selektor im Import-Screen — Konto per Chip wählbar nach PDF-Upload (v1.2.9)
- [x] 4 Konten mit IBANs als Defaults hinterlegt (v1.3.1, 2026-05-02)
      Haushalt Easybank · Privat Olga Easybank · Privat Olga Erste Bank · Privat Manuel Erste Bank
- [x] Karten-Mapping: last4 → Konto-ID (`CARD_CONFIG` in state.js, v1.3.1, 2026-05-02)
      Gmail-Importer erkennt Kartennummer aus Bon → setzt `account` korrekt
- [ ] **Erste Bank Parser** — Kontoauszüge Erste Bank (Manuel + Olga) importierbar machen
- [ ] **Parser für weitere Banken** — N26, Sparkasse, Raiffeisen etc.
      → Muster-PDF je Bank analysieren → eigenen Parser-Branch schreiben
      → Einstieg: N26 PDF-Format (CSV-Export als Alternative prüfen)
- [ ] YNAB-Export-Format (optional)

---

## Phase 6 — Gmail Invoice Matcher ✅ Infrastruktur fertig (v1.2.2, 2026-04-27)

- [x] PDF-Anhänge aus `manuel.rechnungen@gmail.com` via IMAP abrufen (`gmail_finance_importer.py`)
- [x] AI-Extraktion: OpenAI gpt-4o-mini primär, Claude Haiku Fallback
- [x] Firestore-Speicherung unter `household/main/transactions` (kompatibel mit Browser-App)
- [x] PDF-Hash-Dedup (SHA256, AI-unabhängig)
- [x] GitHub Actions: täglich 07:00 UTC + manuell (`.github/workflows/gmail_finance_sync.yml`)
- [x] Single-Label "Rechnungen" — kein Konflikt mit gmail-pdf-sync
- [ ] Gmail OAuth2 im Browser (statt IMAP/App-Passwort) — erst Phase 6b
- [x] Neuer "Rechnungen" Screen im Dashboard — Match-Status pro Rechnung (v1.2.9)
- [x] Matching: importierte Rechnung ↔ Kontoauszug-Buchung mit Score-Chip (v1.3.0)

**Gedanken dazu (siehe unten im Abschnitt "Notizen")**

---

## AI Provider — Dual Support
- [x] Anthropic: Claude Haiku (PDF-Parsing) + Claude Vision (Bon-Extraktion)
- [x] OpenAI: gpt-4o-mini (PDF-Parsing + Bon-PDF) + gpt-4o Vision (Bon-Bild)
- [x] Beide API Keys separat in localStorage (im Bon-Screen eingebbar)
- [x] **API Keys aus Firestore** — Input-Felder entfernt, Keys laden automatisch nach Login (v1.2.0)
- [ ] Abstraktions-Layer `aiProvider.js` für saubere Trennung
- [ ] Fallback: wenn Provider A fehlschlägt → Hinweis, nicht automatischer Wechsel

---

## Bugs / Verbesserungen
- [x] Kategorie manuell ändern (Tap auf Transaktion → Dropdown)
- [x] Lernfunktion: geänderte Kategorien für zukünftige Importe merken — Override-Map in state (2026-04-26)
- [x] Multi-PDF Upload — mehrere Kontoauszüge gleichzeitig importieren (v1.2.1, 2026-04-27)
- [x] dm-Buchungen doppelt — Gmail-Import + PDF-Bankbuchung selber Tag/Betrag → `renderBuchungen` filtert gmail_import heraus, `_autoLinkGmailBons()` verknüpft Bon mit Bankbuchung (v1.3.2, 2026-05-03)
- [x] Sub-Kategorien Duplikate im Dropdown — Aliase entfernt, nur kanonische Namen (v1.3.2, 2026-05-03)
- [x] Pfand-Erkennung: alle österreichischen Varianten im Bon-Prompt (v1.3.2, 2026-05-03)
- [ ] Bessere Fehlerbehandlung für passwortgeschützte PDFs
- [ ] Ladeindikator beim Demo-Button

---

## Infrastruktur
- [ ] GitHub Actions: Automatischer Deploy auf GitHub Pages
- [ ] `.env`-Konzept für Firebase Config (oder direkt in GH Secrets)

---

## Notizen: Gmail Invoice Matcher — Gedanken & Architektur-Entscheidungen

Das Feature-Dokument `gmail-invoice-matcher.md` ist gut durchdacht. Ein paar Punkte zum Nachdenken:

### Was gut gelöst ist
- **Kein Backend** — alles direkt im Browser via fetch() gegen Gmail API. Passt zum bestehenden Stack.
- **Score-basiertes Matching** (100/85/60) statt binär — sinnvoll, da Datum manchmal um 1-2 Tage abweicht (Valuta vs. Buchungsdatum).
- **Firestore als Persistenzlayer** — Duplikat-Check via `gmailMessageId` ist clever.
- **Scope klein halten** — `gmail.readonly` + `gmail.modify` (nur für "gelesen" markieren). Kein Löschen.

### Potenzielle Probleme / offene Fragen

**1. OAuth2 ohne Backend ist knifflig**
- `client_secret` im Browser = sicherheitstechnisch problematisch, auch wenn in `firebase-config.js` und `.gitignore`
- Besser: Google OAuth2 "Installed App" Flow (PKCE, kein client_secret nötig) oder Firebase Auth mit Google Provider als Wrapper
- Alternative: Ein kleiner Firebase Function als Token-Proxy (minimales Backend, nur ~20 Zeilen)

**2. Matching-Genauigkeit**
- Billa-Bon vs. Billa-Buchung: Betrag stimmt oft exakt, Datum ±1 Tag (Buchungsdatum = Tag nach Kauf)
- Amazon: Oft mehrere Buchungen pro Bestellung (Teillieferungen), Matching wird komplexer
- Beste Strategie: Zuerst exakter Betrag-Match, dann Fuzzy-Datum, dann Händler-String-Ähnlichkeit

**3. Claude Vision für PDFs**
- Haiku ist gut für einfache Kassenbons; für komplexe Rechnungen (Amazon mit 10+ Positionen) besser Sonnet
- Alternativ: PDF.js Text-Extraktion zuerst → nur wenn kein Text (gescannter Bon) → Vision API
- Das spart API-Kosten bei digitalen Rechnungen (Tesla, Amazon, Verbund etc.)

**4. Was als nächster Schritt Sinn macht**
- Zuerst Firebase + Firestore fertig bauen (Phase 2) — sonst hat der Invoice Matcher nirgendwo zum Speichern
- Dann: Manueller Upload im Concierge-Screen funktioniert bereits halb — das als Einstieg nutzen
- Gmail API erst in Phase 6 — der OAuth2-Setup ist der aufwändigste Teil

**5. `manuel.rechnungen@gmail.com`**
- Existierende Python-Skripte (`gmail_invoices.py`, `extract_verbund.py`) als Referenz nutzen
- IMAP → Gmail API Umbau: Hauptunterschied ist Auth (OAuth2 statt App-Passwort) und Base64-Decode der Attachments

- [x] Bon-Kategorien-Prüfung: Tesla und andere ausgeschlossene Rechnungen wie in der Aufschlüsselung ausnehmen.

- [x] Bestandszuordnungen speichern: parallele Belegprüfung und sichtbarer Fortschritt/Fehler im Dialog (v1.12.2).

- [x] E-Mail-PDF-Import: keine stille Textkürzung, Feld-/Summenprüfung und Original-PDF-Fallback (v1.13.0).

- [x] E-Mail-Belege auf Haiku 5.5 primär migrieren, OpenAI-Fallback erhalten (v1.13.0).

- [x] Karten 9880/9466/4343 zuordnen und offene Gmail-Bestandskonten beim nächsten Sync nachtragen.
