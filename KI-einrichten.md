# KI einrichten

Die KI wird nicht an einer Stelle eingestellt, sondern je Bereich. Diese Seite zeigt, wo was liegt.

## Übersicht

| Funktion | Anbieter festlegen | Modell festlegen | Ollama-Adresse | Cloud möglich |
|---|---|---|---|---|
| [Aufräumen](Aufräumen) und Tag-Wizard | Einstellungen → LLM Provider → „Aktivieren“ (oder Job-Zuweisung → „Metadaten-Bereinigung“) | beim Anbieter: „Bereinigung-Modell“ | Einstellungen → LLM Provider → Ollama (Lokal) → „Ollama URL“ | ja |
| [Klassifizierer](Klassifizierer) | Einstellungen → Job-Zuweisung → „Dokument-Klassifizierer“ | beim Anbieter: „Klassifizierer-Modell“ (leer = Bereinigung-Modell) | wie oben | ja, außer Azure |
| [OCR](OCR) | OCR → Tab „Einstellungen“ → „OCR Provider“ | OCR → Tab „Einstellungen“ → „OCR Modell“ | OCR → Tab „Einstellungen“ → „Ollama Server URLs“ | nur Mistral OCR |
| [Dokumenten-Chat](Dokumenten-Chat) | fest Ollama (Antwort per API auch OpenAI) | Dokumenten-Chat → Regler-Symbol oben rechts | nur per API, siehe unten | nur die Antwort |
| Doppelte Rechnungen ([Duplikate](Duplikate-und-Ballast)) | fest Ollama | „Chat-Modell“ des Dokumenten-Chats | wie beim Chat | nein |
| OCR-Qualitätsbewertung (Vergleich) | der Cloud-Anbieter mit Key | Auswahl im Vergleich | – | nur Cloud |

Ohne KI funktionieren: „Unerwünschte Dokumente“, exakte Duplikate, leere Korrespondenten/Tags/Typen löschen und der [Cloud-Import](Cloud-Import).

## Ollama: die richtige Adresse

Vorbelegt ist überall `http://localhost:11434`. Im Docker-Container zeigt `localhost` auf den Container selbst, nicht auf deinen Rechner. Das ist der häufigste Stolperstein.

| Ollama läuft … | Adresse |
|---|---|
| auf demselben Rechner wie Docker | `http://host.docker.internal:11434` (unter Linux mit `extra_hosts`, siehe [Installation](Installation)) |
| auf einem anderen Rechner im Netz | `http://<IP-des-Rechners>:11434` |
| als Container im selben Compose-Netz | `http://<dienstname>:11434` |

**Ollama muss Verbindungen aus dem Netz annehmen.** Unter Linux und bei einem anderen Rechner `OLLAMA_HOST=0.0.0.0` setzen und Ollama neu starten. Port 11434 nur im Heimnetz freigeben, nicht ins Internet.

**Probe aus dem Container:**

```bash
docker compose exec backend curl -s http://host.docker.internal:11434/api/tags
```

Kommt eine Liste der Modelle zurück, passt die Adresse.

### Die drei Stellen für die Adresse

Jede gilt nur für ihren Bereich, eine Änderung an einer Stelle wirkt nicht auf die anderen:

1. **Einstellungen → LLM Provider → Ollama (Lokal) → „Ollama URL“**: Aufräumen, Tag-Wizard, Klassifizierer.
   Reihenfolge: Adresse eintragen → „Speichern“ → „Installierte Modelle laden“ → „Bereinigung-Modell“ und „Klassifizierer-Modell“ wählen → „Speichern“ → „Aktivieren“ → „Aktiven Provider testen“.
2. **OCR → Tab „Einstellungen“ → „Ollama Server URLs“**: OCR. Mit der Maus über den Eintrag fahren, „Edit“, ändern, „Save“, danach „Verbindung testen“. Mehrere Server sind möglich (der oberste wird zuerst gefragt). Diese Adresse steuert auch die Anzeige „Ollama Online / Offline“ oben links.
3. **Dokumenten-Chat**: hat noch kein Eingabefeld. Einmal per API setzen, am besten vor dem ersten Indexieren:

   ```bash
   curl -X PUT http://<dein-server>:3001/api/rag/config \
     -H "Content-Type: application/json" \
     -d '{"ollama_base_url":"http://host.docker.internal:11434"}'
   ```

   Kontrolle: `http://<dein-server>:3001/api/rag/health` zeigt bei `embedding` den Wert `"healthy": true`.

## Modelle

Mit diesen Modellen ist das Projekt getestet:

| Zweck | Modell | Hinweis |
|---|---|---|
| Klassifizierer | `qwen3.5:4b` | schneller Allrounder |
| Aufräumen („Bereinigung-Modell“) | `qwen3.5:9b` | findet mehr Schreibweisen derselben Firma als 4b |
| OCR | `qwen3-vl:4b-instruct` | zuverlässig bei IBANs |
| OCR, schnell | `glm-ocr` | gut bei Standard-Dokumenten |
| Chat-Suche (Embedding) | `mxbai-embed-large` | |
| Chat-Antwort | `qwen3.5:4b` | |

```bash
ollama pull qwen3.5:4b
ollama pull qwen3.5:9b
ollama pull qwen3-vl:4b-instruct
ollama pull mxbai-embed-large
```

Der Organizer lädt keine Modelle selbst herunter. Ein Modell, das nicht installiert ist, führt zu Fehlern wie „404 Not Found … /api/chat“ oder „Ollama-Modell … konnte nicht geladen werden“.

Hinweis zu `qwen3-vl:8b-instruct`: Es hat Sicherheitsfilter, die sensible Felder wie IBANs auslassen können. Für vollständige Abschriften die 4b-Variante nehmen.

## Cloud-Anbieter

Einstellungen → LLM Provider → Anbieter aufklappen → „API Key“ eintragen → Modell eintragen → „Speichern“.

- **Fürs Aufräumen** danach „Aktivieren“ klicken. Erst die Marke „Aktiv“ macht den Anbieter zum Aufräum-Anbieter.
- **Für den Klassifizierer** unter Job-Zuweisung bei „Dokument-Klassifizierer“ den Anbieter wählen. Das speichert sofort.
- Angebunden sind OpenAI, Mistral AI, OpenRouter, Anthropic und Azure OpenAI. Azure funktioniert nur beim Aufräumen, nicht beim Klassifizierer.
- „Mistral OCR (nur API-Key)“ ist kein Sprachmodell, sondern nur der Schlüssel für die OCR. Dort nicht „Aktivieren“ klicken.

Was dabei an den Anbieter geht, steht unter [Sicherheit und Datenschutz](Sicherheit-und-Datenschutz). Kurz: beim Aufräumen nur Namen, beim Klassifizieren der Text des Dokuments.

## Was die Anzeigen oben links bedeuten

| Anzeige | prüft |
|---|---|
| „Paperless verbunden“ | die Paperless-Verbindung (nur beim Laden der Seite) |
| „LLM konfiguriert“ | ob ein Anbieter die Marke „Aktiv“ hat, also den Aufräum-Anbieter |
| „Ollama Online / Modell fehlt / Offline“ | nur Adresse und Modell aus dem OCR-Tab, alle 60 Sekunden |
| „Wartet auf Ollama (offline)“ | der Klassifizierer pausiert, weil sein Ollama nicht antwortet |

„Ollama Offline“ kann also stehen, obwohl Klassifizierer und Aufräumen funktionieren, und umgekehrt. Als Funktionsprüfung taugen „Aktiven Provider testen“ (Aufräumen), ein Dokument im Klassifizierer analysieren (schreibt nichts) und „Verbindung testen“ im OCR-Tab.

## Wenn Ollama zeitweise aus ist

Läuft Ollama auf einem Notebook, ist es öfter mal weg. Das ist eingeplant:

- Der **Klassifizierer** im Hintergrund pausiert und macht weiter, sobald Ollama wieder antwortet. Es entstehen keine Fehlereinträge.
- Der **OCR-Watchdog** überspringt den Durchlauf und versucht es im nächsten Intervall wieder.
- **Chat und Aufräumen** melden einen Fehler, wenn man sie in der Zeit benutzt.
