# Dokumenten-Chat

Stell Fragen an dein Archiv, etwa „Wann läuft mein Handyvertrag aus?“. Die Antwort nennt die Dokumente, aus denen sie stammt. Gesucht wird kombiniert nach Stichworten und Bedeutung, danach sortiert ein deutsches Modell die Treffer. Folgefragen und gespeicherte Chats sind möglich.

Seitenleiste → **Dokumenten-Chat**.

Antworten aus mehreren Dokumenten, besonders Summen, können falsch sein. Nimm die Antwort als Wegweiser zum richtigen Dokument.

## Voraussetzungen

Der Chat hat eine **eigene Konfiguration**, unabhängig von den übrigen KI-Einstellungen:

- Die Suche (Embeddings) läuft **immer über Ollama**. Ein Chat nur mit Cloud-Anbietern geht nicht.
- Die Antwort kommt standardmäßig auch von Ollama, per API auch von OpenAI (siehe unten).
- Die beiden Modelle müssen auf dem Ollama-Rechner installiert sein:

  ```bash
  ollama pull mxbai-embed-large   # Suche, rund 670 MB
  ollama pull qwen3.5:4b          # Antwort
  ```

## Einrichten

1. **Ollama-Adresse setzen.** Dafür gibt es noch kein Eingabefeld. Einmal per API:

   ```bash
   curl -X PUT http://<dein-server>:3001/api/rag/config \
     -H "Content-Type: application/json" \
     -d '{"ollama_base_url":"http://host.docker.internal:11434"}'
   ```

   PowerShell:

   ```powershell
   Invoke-RestMethod -Method Put -Uri http://<dein-server>:3001/api/rag/config `
     -ContentType 'application/json' -Body '{"ollama_base_url":"http://host.docker.internal:11434"}'
   ```

   Nicht über die Swagger-Oberfläche: Die füllt alle Felder mit Platzhaltern wie „string“ und zerschießt damit die Einstellungen.

2. **Kontrolle:** `http://<dein-server>:3001/api/rag/health` im Browser öffnen. Erwartet: `"healthy": true` und `"model_available": true`. Unter `models` muss auch das Antwort-Modell stehen.
3. **Modelle prüfen:** auf der Chat-Seite oben rechts das Regler-Symbol (ohne Beschriftung) anklicken. „Embedding-Modell“ und „Chat-Modell“ werden beim Verlassen des Feldes gespeichert.
4. **Indexieren:** „Dokumente jetzt indexieren“. Den Fortschritt siehst du links unten im Block „Index“ und oben links unter „Aktive Jobs“. Währenddessen keine OCR und keine Auto-Klassifizierung laufen lassen, sie teilen sich Ollama.
5. **Erste Frage stellen.** Beim allerersten Mal lädt das Backend ein Sortier-Modell von Hugging Face (rund 540 MB, Internet nötig). Das kann Minuten dauern, die Oberfläche reagiert so lange nicht. Danach geht es schnell.

Ein Aktivieren ist nicht nötig, auch wenn ältere Texte das noch sagen.

## Einstellungen

Hinter dem Regler-Symbol oben rechts:

| Feld | Standard | Bedeutung |
|---|---|---|
| Embedding-Modell | `mxbai-embed-large` | nach einer Änderung „Komplett neu indexieren“ |
| Chat-Modell | `qwen3.5:4b` | wird auch für „Doppelte Rechnungen“ bei den [Duplikaten](Duplikate-und-Ballast) benutzt |
| BM25 Gewicht | 0,3 | wird gespeichert, hat derzeit keine Wirkung |
| Max. Quellen | 8 | so viele Dokumente gehen höchstens an das Modell |
| KI-Anfrage-Verbesserung | an | die Frage wird vor der Suche um Synonyme erweitert (ein zusätzlicher kurzer KI-Aufruf) |
| Kontextueller Index | aus | beim Indexieren ein Kontextsatz je Textabschnitt; deutlich langsamer, braucht Neu-Indexierung |

**Antwort über OpenAI** (die Suche bleibt bei Ollama):

```bash
curl -X PUT http://<dein-server>:3001/api/rag/config -H "Content-Type: application/json" \
  -d '{"chat_model_provider":"openai","chat_model":"gpt-4o-mini"}'
```

Der Key kommt aus Einstellungen → LLM Provider → OpenAI. Dann gehen Frage, Verlauf und die gefundenen Textstellen an OpenAI.

## Den Index aktuell halten

Links unten im Block „Index“ gibt es zwei kleine Symbole (Text nur als Tooltip):

- **links „Neue Dokumente indexieren“:** nimmt nur Dokumente auf, die noch nicht im Index sind. Geänderte Dokumente (neue OCR, neuer Titel) und gelöschte erkennt es nicht.
- **rechts „Komplett neu indexieren“:** löscht den Index **ohne Rückfrage** und baut ihn neu auf. Währenddessen keine Fragen stellen.

Sinnvolle Reihenfolge: erst OCR und Klassifizierung, dann den Index bauen. Ein automatisches Nachindexieren gibt es nicht.

## Typische Probleme

| Problem | Ursache und Lösung |
|---|---|
| Antwort „[Fehler: All connection attempts failed]“ | Die Chat-Adresse zeigt noch auf `localhost`. Per API setzen (Schritt 1). Die Ollama-URL unter Einstellungen gilt nicht für den Chat. |
| Index grün, Antworten trotzdem schwach | Beim Indexieren war Ollama nicht erreichbar oder das Embedding-Modell fehlte; dann sind die Einträge leer. Im Backend-Log nach „Embedding batch … failed“ suchen, Ursache beheben, „Komplett neu indexieren“. |
| „Ollama-Modell … konnte nicht geladen werden“ | Modell nicht installiert. `ollama pull …` oder ein vorhandenes Modell eintragen. |
| Rotes Warnzeichen im Block „Index“, aber kein Text | Den Fehlertext zeigt `http://<dein-server>:3001/api/rag/index/status` im Feld `error_message`. Meist fehlt die Paperless-Verbindung. |
| „Ollama ist gerade belegt“ | OCR-Stapel oder Klassifizierer läuft. Später fragen oder den Stapel stoppen. |
| Klick auf eine Quelle führt ins Leere | Die Paperless-URL ist für den Browser nicht erreichbar, siehe [Installation](Installation#paperless-verbinden). |
| Antwort ohne Quellen | Noch nichts indexiert oder nichts gefunden; dann antwortet das Modell frei. Eine belegte Antwort zeigt „N Quellen“. |

## Von außen abfragen

Unter Einstellungen → „Externe API (RAG Chat)“ lassen sich API-Keys erzeugen und die Schnittstelle unter `/docs` ansehen; Beispiele stehen unter [API für eigene Programme](API). Achtung: Die Chat-Schnittstelle nimmt auch Anfragen ohne Key an. Mehr unter [Sicherheit und Datenschutz](Sicherheit-und-Datenschutz).
