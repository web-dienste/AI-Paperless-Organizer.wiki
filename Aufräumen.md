# Aufräumen

Findet doppelte Korrespondenten, Dokumenttypen und Tags („Telekom“, „Deutsche Telekom“, „Telekom GmbH“) und führt sie zusammen. Dazu kommt ein Tag-Wizard für gewachsene Tag-Sammlungen.

Zu finden in der Seitenleiste unter **Aufräumen** (die Gruppe ist anfangs zugeklappt): „1. Korrespondenten“, „2. Dokumententypen“, „3. Tags“. Der Tag-Wizard steckt unter „3. Tags“ → „Cleanup Wizard“ oder auf dem Dashboard unter „Tag Wizard“.

## Voraussetzungen

- Paperless ist verbunden.
- Ein Anbieter ist **aktiv**: Einstellungen → LLM Provider → beim gewünschten Anbieter „Aktivieren“, danach „Aktiven Provider testen“. Ohne aktiven Anbieter endet jede Analyse mit „Ist ein LLM Provider konfiguriert?“. Siehe [KI einrichten](KI-einrichten).
- Empfohlenes Modell mit Ollama: `qwen3.5:9b` als „Bereinigung-Modell“.
- **Backup von Paperless.** Zusammenführen und Löschen lassen sich nicht zurücknehmen.

An die KI gehen dabei **nur die Namen** der Einträge, keine Dokumentinhalte. Ausnahmen im Wizard: Schritt 3 schickt zusätzlich die Dokumentanzahl je Tag mit, die Schritte 4 und 5 zusätzlich die Namen aller Korrespondenten bzw. Dokumenttypen.

## Ablauf: Korrespondenten, Dokumenttypen, Tags

Empfohlene Reihenfolge wie in der Seitenleiste: erst Korrespondenten, dann Dokumenttypen, dann Tags.

1. **„Aktualisieren“** klicken. Namen und Dokumentanzahlen kommen aus einem Zwischenspeicher, der 30 Minuten alt sein kann.
2. **„{n} Leere entfernen“** (erscheint nur, wenn es Einträge ohne Dokumente gibt): Liste prüfen, alles ist vorausgewählt. Unerwünschtes abhaken, dann „{n} löschen“. Das löscht in Paperless. Hinweis: Auch leere Einträge können für Zuweisungsregeln gebraucht werden.
3. **„Mit KI analysieren“** → im Dialog Modell und geschätzte Token prüfen → „Analyse starten“. Auf der Tags-Seite startet die Analyse ohne Dialog.
4. Die Ansicht wechselt auf **„Vorschläge ({n})“**. Für jede Gruppe:
   - „KI-Begründung“ lesen, bei Zweifel „Vorschau“ öffnen (zeigt bis zu 5 Dokumente des Eintrags).
   - Einträge, die nicht dazugehören, abhaken.
   - Mit **„Als Ziel“** den Eintrag wählen, der bestehen bleiben soll. Sein Name bleibt.
   - **„Zusammenführen ({n} Einträge)“** oder „Ignorieren“.

### Was beim Zusammenführen passiert

- Alle Dokumente der angehakten Einträge bekommen den Ziel-Eintrag, danach werden die übrigen Einträge **in Paperless gelöscht**.
- Das geschieht **sofort beim Klick, ohne Rückfrage**. Vorausgewählt sind alle Mitglieder der Gruppe.
- **Das Feld „Zielname“ benennt nichts um.** Es landet nur im Verlauf. Wer einen neuen Namen will, wählt das passende Ziel oder benennt den Eintrag danach in Paperless um.
- Scheitert die Änderung einzelner Dokumente, wird der alte Eintrag trotzdem gelöscht, und diese Dokumente verlieren ihre Zuordnung. Nach großen Zusammenführungen deshalb „Aktualisieren“ klicken und im Backend-Log (`docker compose logs backend`) nach „Error updating document“ suchen.

### Gespeicherte Analysen

- Jede Analyse wird automatisch gespeichert, eine pro Bereich. „Mit KI analysieren“ zeigt dann „✓ gespeichert“ und bietet „Gespeicherte Analyse laden“ an, ohne neuen KI-Aufruf.
- **Beim ersten Zusammenführen wird die gespeicherte Analyse gelöscht.** Die restlichen Vorschläge gibt es danach nur noch auf der offenen Seite. Also alle Gruppen in einem Rutsch abarbeiten und erst danach die Seite wechseln.

### Ignorieren

- **„Ignorieren“** an einer Gruppe blendet sie nur aus, bis du die Seite verlässt.
- **Das Verbots-Symbol an einem Eintrag** setzt ihn dauerhaft auf die Ignorierliste. Verwalten unter Einstellungen → „Ignorierte Einträge“.
- Tipp: Erst den Eintrag ignorieren, dann „Als Ziel“ neu setzen und die übrigen anhaken.

### Große Archive

Werden die Namen zu viele für ein Modell, teilt der Organizer sie alphabetisch in Pakete zu höchstens 200 Namen und führt die Ergebnisse am Ende zusammen. Mit Ollama dauert ein Paket je nach Rechner eine knappe Minute. Vorher „Leere entfernen“ verkürzt die Liste.

### Dokumenttypen

Der Standard-Prompt fasst auch verwandte Typen zusammen, etwa „Auftrag“, „Auftragsbestätigung“ und „Bestellung“. Solche Gruppen abhaken oder ignorieren, wenn du die Typen getrennt willst. Den Prompt kannst du unter Seitenleiste → **Prompts** anpassen.

## Tag-Wizard

Der Wizard hat **sechs Schritte**:

| Schritt | Was er findet | KI | Vorsicht |
|---|---|---|---|
| 1. Leere Tags löschen | Tags ohne Dokumente | nein | alles vorausgewählt |
| 2. Einzelgänger-Tags | Tags mit genau einem Dokument | nein | **alles vorausgewählt**, auch Arbeits-Tags wie ein Posteingangs-Tag |
| 3. Unsinnige Tags | Tags ohne erkennbaren Sinn | ja | „Geschützte Tags“ (Standard: `INBOX`, `ai-done`, `paperless-ai`, `TODO`, `*@*`) wirken nur hier |
| 4. Korrespondenten-Tags | Tags, die eigentlich Firmen oder Personen sind | ja | **entfernt nur die Tags**, siehe unten |
| 5. Dokumententyp-Tags | Tags, die eigentlich Dokumenttypen sind | ja | **entfernt nur die Tags**, siehe unten |
| 6. Ähnliche zusammenlegen | Varianten desselben Tags | ja | zusammengeführt wird auf der Tags-Seite |

So gehst du vor:

- **Vorher „Neu laden“** klicken, damit die Anzahlen stimmen.
- **In den Schritten 1 und 2 zuerst „Keine“ klicken** und dann gezielt anhaken. Der Knopf „{n} Tags löschen“ löscht ohne Rückfrage.
- **Schritte 4 und 5:** Die Anzeige „→ Korrespondent: X“ bzw. „→ Dokumententyp: X“ ist nur ein Hinweis. Der Wizard weist den Dokumenten **nichts** zu, er löscht nur die Tags. Wer die Information behalten will, setzt Korrespondent bzw. Typ vorher in Paperless (nach dem Tag filtern, Massenbearbeitung) und entfernt erst dann den Tag.
- **Schritt 6** startet nur die Analyse. Danach unter „3. Tags“ → „Mit KI analysieren“ → „Gespeicherte Analyse laden“ → „Vorschläge“ zusammenführen.
- Tags, die dauerhaft bleiben sollen, über das Verbots-Symbol „Auf Ignorier-Liste setzen“. Das gilt je Schritt.

## Prompts anpassen

Seitenleiste → **Prompts**: sechs Vorlagen für die Aufräum-Analysen (Korrespondenten, Tags, Dokumenttypen gruppieren; sinnlose Tags; Tags als Korrespondenten bzw. Dokumenttypen). „Auf Standard zurücksetzen“ stellt den Originaltext wieder her. Die Prompts des Klassifizierers liegen woanders, siehe [Klassifizierer](Klassifizierer).

## Typische Probleme

| Problem | Ursache und Lösung |
|---|---|
| „Fehler bei der Analyse. Ist ein LLM Provider konfiguriert?“ | Kein Anbieter aktiv oder Modell nicht installiert. „Aktivieren“ klicken, dann „Aktiven Provider testen“; der Test zeigt den echten Fehlertext. |
| Nach einem Fehler steht trotzdem „Keine ähnlichen … gefunden“ | Das leere Ergebnis wurde gespeichert. Ursache beheben, dann „Neue Analyse starten“ statt „Gespeicherte Analyse laden“. |
| Vorschaubilder bleiben grau | Die Paperless-URL ist für den Browser nicht erreichbar, siehe [Installation](Installation#paperless-verbinden). |
| „{n} Leere entfernen“ zeigt Einträge, die inzwischen Dokumente haben | Zwischenspeicher. Vor jedem Löschen „Aktualisieren“. |

Mehr unter [Fehlerbehebung](Fehlerbehebung).
