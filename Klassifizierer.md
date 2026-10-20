# Klassifizierer

Schlägt für ein Dokument Titel, Tags, Korrespondent, Dokumenttyp, Speicherpfad, Erstelldatum und auf Wunsch Custom Fields vor, von Hand für einzelne Dokumente oder automatisch im Hintergrund.

Seitenleiste → **KI-Klassifizierer**. Sechs Tabs: „Klassifizieren“, „Benchmark“, „Prüfen“, „Tag-Ideen“, „Einstellungen“, „Verlauf“.

## Anbieter und Modell

Beides wird **nicht** auf der Klassifizierer-Seite eingestellt:

- **Anbieter:** Einstellungen → Job-Zuweisung → „Dokument-Klassifizierer“ (speichert sofort).
- **Modell:** Einstellungen → LLM Provider → beim Anbieter „Klassifizierer-Modell“. Leer heißt: es gilt das „Bereinigung-Modell“.
- **Kontrolle:** KI-Klassifizierer → Tab „Einstellungen“ → Karte „Provider“ zeigt, was wirklich benutzt wird.

Der Schalter „Aktivieren“ und „Aktiven Provider testen“ betreffen nur das [Aufräumen](Aufräumen), nicht den Klassifizierer. Azure OpenAI wird vom Klassifizierer nicht unterstützt.

Empfohlen mit Ollama: `qwen3.5:4b`. Mit Ollama sieht das Modell bis zu 10.000 Zeichen des Dokuments, mit OpenAI bis zu 15.000.

## Von Hand klassifizieren

Tab **„Klassifizieren“**:

1. Dokument-ID eintragen (steht in der Paperless-Adresse: `/documents/123/details`) → „Analysieren“. Bis hier wird nichts nach Paperless geschrieben.
2. Die Vorschläge prüfen und korrigieren. Graue Tags gibt es schon in Paperless; „Neu -- wird erstellt“ am Korrespondenten heißt, er wird beim Anwenden angelegt. Über das Suchfeld lässt sich stattdessen ein vorhandener wählen.
3. „Anwenden“ schreibt sofort nach Paperless. „Anwenden & Weiter“ lädt danach gleich das nächste Dokument.

Die angezeigte Tag-Liste ist beim Anwenden maßgeblich: Was dort fehlt, ist danach auch am Dokument weg.

## Automatisch klassifizieren

Tab **„Prüfen“** → Karte „Auto-Klassifizierung“ → „Starten“. Der Job läuft im Hintergrund weiter, auch nach einem Neustart, bis du ihn stoppst. Oben links steht dann „Klassifizierer aktiv“.

**Auswahl, welche Dokumente:**

| Auswahl | bearbeitet |
|---|---|
| „Neue Dokumente (DB-Modus)“ | jedes Dokument, das im Verlauf des Organizers noch keinen Eintrag hat, also beim ersten Start das ganze Archiv |
| „Nur mit Tag (Tag-Modus)“ | nur Dokumente mit dem gewählten Auslöser-Tag; der Tag wird danach entfernt. Gut zum Testen mit wenigen Dokumenten |

**Wichtig zum „Modus“:** „Immer prüfen“ und „Auto-Anwenden (nur unsichere prüfen)“ verhalten sich derzeit gleich. Vollständige Ergebnisse (Titel, mindestens ein Tag, Korrespondent oder Typ) werden **sofort nach Paperless geschrieben**. Nur unvollständige landen in der Prüf-Warteschlange. Wer erst einmal nur schauen will, nimmt den Tag-Modus mit wenigen Testdokumenten oder klassifiziert von Hand.

Weitere Einstellungen in der Karte:

- **Intervall:** Pause zwischen zwei Durchläufen (1 bis 60 Minuten). Zwischen zwei Dokumenten liegen 2 Sekunden.
- **Dokumente mit diesen Tags überspringen:** etwa Dokumente, die schon ein anderer Workflow bearbeitet hat.
- **Ollama aus:** Ist der Ollama-Rechner nicht erreichbar, pausiert der Job („Wartet auf Ollama (offline)“) und macht weiter, sobald er wieder da ist. Fehlereinträge entstehen dabei keine.
- Der Job wartet, solange die OCR oder der Chat Ollama gerade belegen.

**Prüf-Warteschlange:** Einen Eintrag anklicken öffnet ihn im Tab „Klassifizieren“ zum Prüfen; „Anwenden & Nächste Prüfung“ arbeitet die Liste ab. „Alle verwerfen“ entfernt die Einträge, im DB-Modus werden diese Dokumente aber beim nächsten Durchlauf neu klassifiziert.

**Tag-Ideen:** Neue Tags, die die KI vorgeschlagen, aber nicht angelegt hat. Einzeln oder gesammelt „Erstellen & Zuweisen“ oder verwerfen.

## Einstellungen

Tab **„Einstellungen“** → „Aktive Felder & Filter“. Je Feld ein Häkchen (klassifizieren ja/nein) und ein Pfeil für die Details. Gespeichert wird mit **„Einstellungen speichern“** ganz unten; eine Erfolgsmeldung gibt es nicht. Speicherpfad-Profile und Custom Fields haben eigene Speicher-Knöpfe, siehe unten.

**Eigene Prompts:** Jedes Feld hat eine „Anweisung (direkt bearbeitbar)“. Das sind die Prompts des Klassifizierers; die Seite „Prompts“ in der Seitenleiste gehört zum Aufräumen. Die Anweisung für „Dokumenttyp“ wirkt nur mit Cloud-Anbietern.

### Tags

- **Tag-Verhalten:** Standard „Nur bestehende Tags -- keine neuen“. Mit „Bestehende bevorzugen + neue vorschlagen“ landen neue Vorschläge unter „Tag-Ideen“.
- **Min Tags / Max Tags:** Standard 1 bis 5.
- **Bestehende Tags behalten:** Standard an. Aus heißt: die automatische Klassifizierung ersetzt die Tags. Dann System-Tags unter „Geschützte Tags“ eintragen (etwa `INBOX`, `ocr*`), sonst gehen sie verloren.
- **Ignore-Tags:** Tags, die die KI nie vorschlagen oder anfassen soll. Für System- und Workflow-Tags besser als die Abwahl-Liste darunter, denn abgewählte Tags werden beim Anwenden von Hand vom Dokument entfernt.

### Korrespondent

- Mit Ollama übernimmt die KI den Namen aus dem Dokument. Gibt es ihn in Paperless noch nicht genau so, wird er beim Anwenden **neu angelegt**, auch wenn „Nur bestehende -- keine neuen anlegen“ eingestellt ist (diese Einstellung wird derzeit nicht ausgewertet). Cloud-Anbieter suchen im Bestand nach.
- Gegen Dubletten helfen „KI-Prompt: Kurznamen bevorzugen“, „Post-Processing: Rechtsformen entfernen“ und die **„Intelligente Korrespondenten-Zuordnung“** (Beta): Sie nimmt einen vorhandenen Korrespondenten, wenn der Name nach dem Bereinigen gleich oder sehr ähnlich ist.
- **Ignorliste:** Namen, die nie als Korrespondent vorgeschlagen werden, etwa Personennamen aus Speicherpfaden.
- Was trotzdem doppelt entsteht, räumst du mit dem [Aufräumen](Aufräumen) zusammen.

### Dokumenttyp

Nur vorhandene Typen aus Paperless, es werden nie neue angelegt. Lege vorher ein Grundgerüst an Typen an.

### Speicherpfad

- **„Zuweisung bei vorhandenem Pfad“** steht standardmäßig auf „Immer zuweisen“, die KI überschreibt also vorhandene Pfade. Sicherer: „Vorhandenen behalten“ oder „Behalten — außer bei diesen Pfaden“.
- Die KI sieht nur Pfade mit **gespeichertem Profil**: Zeile „Speicherpfad“ aufklappen, je Pfad Person, Typ und am besten einen „Kontext-Prompt“ ausfüllen, dann **„Profile speichern“** und zusätzlich „Einstellungen speichern“.
- Neue Pfade erst in Paperless anlegen, dann „Paperless sync“.

### Erstelldatum

„Bekannte Daten ignorieren“: Daten, die nie als Erstelldatum übernommen werden sollen, etwa Geburtsdaten.

### Custom Fields

1. Die Felder in Paperless anlegen, dann „Paperless sync“.
2. Häkchen „Custom Fields“ setzen und aufklappen, Felder anhaken. Für übliche Namen (Rechnungsnummer, Betrag, IBAN, Kundennummer, Fälligkeitsdatum …) ist der Prompt schon vorbelegt. Optional eine Prüfung per Regex.
3. **„Felder speichern“**, danach „Einstellungen speichern“.

Mit Ollama wertet der Custom-Field-Schritt nur die ersten 4.000 Zeichen aus. Beträge am Ende langer Rechnungen können dann fehlen.

### Status-Tags

Optional setzt der Klassifizierer Tags wie „KI-klassifiziert“, „KI-prüfen“ oder „KI-tag-ideen“ in Paperless. Dauerhaft ein- und ausgeschaltet werden sie im Tab „Prüfen“, wenn dort der Tag-Modus gewählt und der Job gestoppt ist.

## Benchmark

Tab **„Benchmark“**: dasselbe Dokument mit 2 bis 6 Anbieter-Modell-Paaren nacheinander klassifizieren und vergleichen, auch lokal gegen Cloud mit Kostenschätzung. Schreibt nichts nach Paperless. Modell je Zeile ausdrücklich wählen.

## Verlauf

Tab **„Verlauf“**: Zahlen (gesamt, klassifiziert, offen, Cloud-Kosten), Läufe je Modell und die letzten 50 Einträge zum Nachbessern. Eine Rückgängig-Funktion gibt es nicht.

## Typische Probleme

| Problem | Ursache und Lösung |
|---|---|
| „All connection attempts failed“ | Ollama-Adresse. Siehe [KI einrichten](KI-einrichten#ollama-die-richtige-adresse). |
| „404 Not Found … /api/chat“ | Modell auf dem Ollama-Rechner nicht installiert. `ollama pull …`, Namen exakt wie in `ollama list` eintragen. |
| „API Error: 500 Internal Server Error“ | Meist Cloud-Anbieter ohne Key oder Azure gewählt. Job-Zuweisung und Key prüfen, Backend-Log ansehen. |
| Nach rund drei Minuten leere Vorschläge | Ein Aufruf an Ollama hat das Zeitlimit von 180 Sekunden überschritten. Kleineres Modell oder schnellerer Rechner, OCR nicht gleichzeitig laufen lassen. |
| Einstellungen nach Seitenwechsel weg | Nicht gespeichert. „Einstellungen speichern“, „Profile speichern“ und „Felder speichern“ sind drei getrennte Knöpfe. |
| Keine Tag-Vorschläge, alles landet in der Prüf-Warteschlange | In Paperless gibt es zu wenige Tags und „Nur bestehende Tags“ ist eingestellt. |

Mehr unter [Fehlerbehebung](Fehlerbehebung).
