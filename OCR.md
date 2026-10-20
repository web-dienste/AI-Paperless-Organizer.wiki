# OCR

Liest schlecht erkannte Scans mit einem Vision-Modell neu ein, lokal über Ollama oder in der Cloud über Mistral OCR. Einzeln, im Stapel oder dauerhaft im Hintergrund.

Seitenleiste → **OCR**. Acht Tabs: „Verarbeitung“, „Einzel-OCR“, „Vergleich“, „Prüfen“, „Fehler“, „Ignoriert“, „Statistiken“, „Einstellungen“.

**Was geschrieben wird:** Der Organizer ersetzt in Paperless den Text des Dokuments, den Paperless für Suche und KI verwendet. Er schreibt keine neue Textebene in die PDF-Datei. Ein späteres „Erneut verarbeiten“ in Paperless würde den Text wieder durch Tesseract ersetzen.

## Einrichten

Die OCR hat **eigene Einstellungen**: OCR → Tab „Einstellungen“ (nicht die Seite „Einstellungen“ in der Seitenleiste).

1. **OCR Provider:** „Ollama Vision“ (lokal, Standard) oder „Mistral OCR (Cloud)“. Bei Mistral geht die komplette PDF-Datei an Mistral. Den Key dafür trägst du unter Einstellungen → LLM Provider → „Mistral OCR (nur API-Key)“ ein (dort nicht „Aktivieren“ klicken).
2. **Ollama Server URLs:** Den vorbelegten Eintrag `http://localhost:11434` ersetzen (Maus darüber → „Edit“ → „Save“), siehe [KI einrichten](KI-einrichten#ollama-die-richtige-adresse). Mehrere Server sind möglich, der oberste wird zuerst gefragt.
3. **OCR Modell:** auf den Kreispfeil „Modelle neu laden“ klicken und ein Vision-Modell wählen. Empfohlen: `qwen3-vl:4b-instruct`. Die Liste zeigt alle Modelle des Servers, auch solche ohne Bildverständnis. Vorbelegt ist `qwen2.5vl:7b`.
4. **„Verbindung testen“**. Erwartet: „Server erreichbar: Ja“ und „Modell verfügbar: Ja“. Der Test speichert dabei auch alle Felder.
5. **„Automatische Überwachung“ (Watchdog) vorerst aus lassen.**

Weitere Einstellungen:

- **Auflösung:** Standard 1344 Pixel. Die Einstellung wirkt nur nach oben; für weniger Grafikspeicher lieber ein kleineres Modell wie `glm-ocr` nehmen.
- **Smart-Skip:** Standard an. Digitale PDFs mit eingebettetem Text werden nicht durch das Modell geschickt, sondern ihr Text übernommen. Bei langen digitalen PDFs fehlen dann hintere Seiten; wer viele davon hat, schaltet Smart-Skip aus.
- Nach Änderungen **„Speichern“** klicken. Eine Erfolgsmeldung gibt es nicht; zur Kontrolle den Tab neu öffnen.

## Die vier OCR-Tags

Der Organizer steuert die OCR über feste Tags in Paperless und legt sie selbst an:

| Tag | Bedeutung |
|---|---|
| `runocr` | Eingang für den Stapel im Modus „Tag“; wird nach der Verarbeitung entfernt |
| `ocrfinish` | fertig; solche Dokumente überspringt der Stapel |
| `ocrpruefen` | neues Ergebnis wartet auf Prüfung (in der Oberfläche „ocrprüfen“ geschrieben) |
| `ocrfehler` | fehlgeschlagen oder auf der Ignorier-Liste |

Wer den Klassifizierer Tags ersetzen lässt, trägt `ocr*` dort unter „Geschützte Tags“ ein. Sonst verlieren Dokumente `ocrfinish` und werden erneut erkannt.

## Ein Dokument neu einlesen

Tab **„Einzel-OCR“**: Paperless-ID eintragen → „Start“. Das Ergebnis erscheint in drei Spalten: PDF, bisheriger Text, neuer Text, dazu der Textumfang in Prozent. Erst **„Neuen Text übernehmen“** schreibt nach Paperless.

- **„Neuberechnung erzwingen (Force OCR)“** umgeht Smart-Skip und den Zwischenspeicher der Seiten. Für einen echten Modelltest anhaken.
- Sehr lange Dokumente brechen hier nach 15 Minuten ab. Die verarbeitest du besser über den Stapel im Modus „Manuell“, der läuft im Hintergrund.

## Stapel

Tab **„Verarbeitung“** → „Batch Processing“:

| Modus | bearbeitet |
|---|---|
| „Alle“ (vorausgewählt) | **alle** Dokumente ohne `ocrfinish`, `ocrpruefen`, `ocrfehler`, beim ersten Mal also das ganze Archiv |
| „Tag“ | nur Dokumente mit `runocr` |
| „Manuell“ | die eingetragenen IDs |

- Für den Anfang „Tag“ wählen und `runocr` in Paperless an ein paar Testdokumente hängen.
- Den Schalter **„Tag "ocrfinish" setzen“** anlassen. Er ist das einzige Merkmal, an dem der Stapel erledigte Dokumente erkennt.
- Während ein Stapel läuft, belegt er Ollama für die ganze Dauer. Klassifizierer und Chat warten so lange. Zum Freigeben „Stoppen“ statt „Pausieren“.

## Grenzen

- **Ab 50 Seiten oder über 12 MB** lehnt die OCR mit Ollama ein Dokument ab und setzt es auf die Ignorier-Liste. „Force OCR“ ändert daran nichts. Mit Mistral OCR gelten die Grenzen nicht.
- Passwortgeschützte PDFs landen ebenfalls auf der Ignorier-Liste.

## Prüfen, Fehler, Ignoriert

- **„Prüfen“:** Neue Ergebnisse mit weniger als der Hälfte des alten Textumfangs. Aktionen „Neu-OCR“, „Übernehmen“, „Verwerfen“, „Ignorieren“. Diese entfernen den Tag `ocrpruefen` nicht (nur „Alle Originale behalten“ tut das); sonst den Tag danach in Paperless entfernen.
- **„Fehler“:** „Retry“ je Dokument oder „Ignorieren“. Läuft der Watchdog, versucht er Fehler alle 6 Stunden und nach jedem Neustart erneut. Ohne Watchdog bleiben sie liegen.
- **„Ignoriert“:** „Entfernen“ nimmt ein Dokument von der Liste, der Tag `ocrfehler` bleibt aber in Paperless und muss dort von Hand weg, bevor der Stapel das Dokument wieder nimmt.

## Watchdog

OCR → Tab „Einstellungen“ → „Automatische Überwachung“ einschalten → Intervall setzen → „Speichern“.

- Der Watchdog verarbeitet **alle** Dokumente ohne die drei Status-Tags, also auf Dauer das ganze Archiv, und neue Dokumente, sobald sie ankommen. Nur einschalten, wenn das gewollt ist.
- Er startet nach jedem Neustart des Containers von selbst.
- Ist Ollama nicht erreichbar, überspringt er den Durchlauf, ohne Dokumente als fehlerhaft zu markieren.
- Nach Änderungen an Adresse, Modell oder Paperless-Zugang einmal **aus → Speichern → an → Speichern**. Er arbeitet sonst mit den alten Werten weiter.

## Modell-Vergleich

Tab **„Vergleich“**: dasselbe Dokument mit bis zu fünf Modellen nacheinander erkennen und die Texte nebeneinander sehen. Voreingestellt ist Seite 1; „0“ heißt alle Seiten, das nur bei kurzen Dokumenten verwenden.

Danach bewertet auf Wunsch ein Cloud-Modell die Ergebnisse in zehn Kategorien (IBAN, Beträge, Daten, erfundener Text …). Dafür braucht es einen Cloud-Anbieter mit Key, Ollama geht dafür nicht. Hinweis: Dabei gehen die erkannten Texte an diesen Anbieter.

Ergebnisse aus dem eigenen Test stehen im [OCR-Benchmark](https://github.com/web-dienste/AI-Paperless-Organizer/tree/main/docs/ocr-benchmark). Wichtigste Erkenntnis: `qwen3-vl:8b-instruct` lässt wegen Sicherheitsfiltern IBANs weg, die 4b-Variante nicht.

## Typische Probleme

| Problem | Ursache und Lösung |
|---|---|
| „Ollama Offline“, Modellliste leer | Adresse im OCR-Tab. Die Ollama-URL unter Einstellungen → LLM Provider gilt nicht für die OCR. |
| „Modell verfügbar: Nein“ | Modell auf dem Ollama-Rechner installieren (`ollama pull qwen3-vl:4b-instruct`). |
| Watchdog läuft, verarbeitet aber nichts Neues | Nach einer Einstellungsänderung nicht neu gestartet: aus, speichern, an, speichern. |
| Mit Mistral OCR startet der Watchdog nie | Er prüft vorher trotzdem Ollama. Ohne erreichbares Ollama den Stapel von Hand starten. |
| „Dokument hat N Seiten (Grenze: 50)“ | Grenze für Ollama. Dokument teilen oder Mistral OCR verwenden. |

Mehr unter [Fehlerbehebung](Fehlerbehebung).
