# Fehlerbehebung

Die häufigsten Probleme, sortiert nach Bereich. Weitere stehen auf den Seiten der einzelnen Funktionen.

**Erste Hilfe:**

- Backend-Log ansehen: `docker compose logs --tail 200 backend`
- Läuft das Backend? `http://<dein-server>:3001/api/health`
- Erreicht der Container Ollama? `docker compose exec backend curl -s http://host.docker.internal:11434/api/tags`
- Die Anzeigen oben links werden teils nur beim Laden der Seite aktualisiert: Seite neu laden (F5).

## Start und Verbindung

| Problem | Ursache und Lösung |
|---|---|
| Nach `docker compose up -d --build` ist auf Port 3001 nichts | Beim Selbstbau ist die Oberfläche auf Port **8088**. |
| „port is already allocated“ für 8000 | Das README-Beispiel veröffentlicht das Backend auf 8000, wo meist Paperless läuft. Die Zeile streichen, sie wird nicht gebraucht. |
| Frontend startet ständig neu | Der Backend-Dienst heißt nicht `backend` (etwa bei einzeln angelegten Containern). |
| Nach Wechsel der Compose-Datei sind alle Einstellungen weg | Anderer Datenordner: das README-Beispiel nutzt `./data`, die Repo-Dateien `./backend/data`. Einen festlegen, Inhalt verschieben. |
| Raspberry Pi / ARM-NAS: Image startet nicht | Die Images gibt es nur für x86-64. |
| „Verbindung erfolgreich!“, aber oben „Paperless nicht verbunden“ | Der Test erkennt Paperless auch ohne gültigen Token an der Anmeldeseite. Token neu eintragen, Seite neu laden. |
| Vorschaubilder grau, Links ins Leere | Die Paperless-URL ist für den Browser nicht erreichbar (`host.docker.internal`, Docker-Dienstname). LAN-IP oder Domain eintragen. |

## Ollama

| Problem | Ursache und Lösung |
|---|---|
| „All connection attempts failed“ | Die Ollama-Adresse steht noch auf `http://localhost:11434`. Je Bereich ändern, siehe [KI einrichten](KI-einrichten#die-drei-stellen-für-die-adresse). |
| Unter Linux wird `host.docker.internal` nicht gefunden | `extra_hosts: ["host.docker.internal:host-gateway"]` beim Backend ergänzen oder die LAN-IP nehmen. |
| Adresse stimmt, Verbindung wird trotzdem abgelehnt | Ollama lauscht nur auf 127.0.0.1. `OLLAMA_HOST=0.0.0.0` setzen, Ollama neu starten, Firewall für Port 11434 im Heimnetz öffnen. |
| „404 Not Found … /api/chat“ oder „Modell … konnte nicht geladen werden“ | Modell nicht installiert. `ollama pull <modell>`, Namen exakt wie in `ollama list`. |
| „Installierte Modelle laden“ tut nichts | Der Knopf nimmt die gespeicherte Adresse. Erst „Speichern“, dann laden. |
| „Ollama Offline“ oben links, Klassifizierer läuft aber | Die Anzeige prüft nur die OCR-Adresse. |
| „Wartet auf Ollama (offline)“ | Der Klassifizierer pausiert, bis Ollama wieder antwortet. Das ist gewollt. |
| „Ollama ist gerade belegt“ | Ein OCR-Stapel oder der Klassifizierer benutzt Ollama. Warten oder den Stapel stoppen. |

## KI-Anbieter

| Problem | Ursache und Lösung |
|---|---|
| Aufräumen: „Ist ein LLM Provider konfiguriert?“ | Kein Anbieter aktiv. Einstellungen → LLM Provider → „Aktivieren“, dann „Aktiven Provider testen“. |
| Klassifizierer: „API Error: 500 Internal Server Error“ | Meist Cloud-Anbieter ohne Key oder Azure gewählt (vom Klassifizierer nicht unterstützt). |
| Nach „Aktivieren“ bei „Mistral OCR (nur API-Key)“ scheitert jede Analyse | Das ist nur der OCR-Schlüssel. Einen echten Sprach-Anbieter aktivieren. |

## Aufräumen

| Problem | Ursache und Lösung |
|---|---|
| Name nach dem Zusammenführen nicht wie im Feld „Zielname“ | Das Feld benennt nichts um. Den passenden Eintrag mit „Als Ziel“ wählen oder in Paperless umbenennen. |
| Restliche Vorschläge nach Seitenwechsel weg | Die gespeicherte Analyse wird beim ersten Zusammenführen gelöscht. Alle Gruppen in einem Rutsch abarbeiten. |
| Tag-Wizard Schritt 4/5: Tags weg, Korrespondent nicht gesetzt | Die Schritte löschen nur die Tags. Vorher in Paperless zuweisen. |
| Ignorierte Vorschläge kommen wieder | „Ignorieren“ an der Gruppe gilt nur bis zum Verlassen der Seite. Dauerhaft: Verbots-Symbol am Eintrag. |

## Klassifizierer

| Problem | Ursache und Lösung |
|---|---|
| Auto-Klassifizierung hat geschrieben, obwohl „Immer prüfen“ gewählt war | Beide Modi schreiben vollständige Ergebnisse sofort. Zum Testen den Tag-Modus mit wenigen Dokumenten verwenden. |
| Neue Korrespondenten trotz „Nur bestehende“ | Die Einstellung wird noch nicht ausgewertet; mit Ollama wird der Name aus dem Dokument übernommen. „Intelligente Korrespondenten-Zuordnung“ einschalten, Dubletten beim Aufräumen zusammenführen. |
| Vorhandene Speicherpfade überschrieben | Standard ist „Immer zuweisen“. Auf „Vorhandenen behalten“ stellen. |
| Einstellungen nach Seitenwechsel weg | Drei getrennte Speicher-Knöpfe: „Einstellungen speichern“, „Profile speichern“, „Felder speichern“. |
| Nach drei Minuten leere Vorschläge | Zeitlimit eines Ollama-Aufrufs (180 s). Kleineres Modell, OCR nicht parallel. |

## OCR

| Problem | Ursache und Lösung |
|---|---|
| Stapel nimmt sich das ganze Archiv vor | Modus „Alle“ ist vorausgewählt. Für Tests „Tag“ mit `runocr`. |
| Watchdog übernimmt geänderte Adresse nicht | Einmal aus, speichern, an, speichern. |
| „Grenze: 50“ Seiten bzw. „12 MB“ | Feste Grenze mit Ollama. Dokument teilen oder Mistral OCR. |
| Dokument wird nach „Entfernen“ von der Ignorier-Liste nicht verarbeitet | Der Tag `ocrfehler` bleibt in Paperless. Von Hand entfernen. |

## Dokumenten-Chat

| Problem | Ursache und Lösung |
|---|---|
| „[Fehler: All connection attempts failed]“ | Die Chat-Adresse hat kein Eingabefeld. Per API setzen, siehe [Dokumenten-Chat](Dokumenten-Chat#einrichten). |
| Index grün, Antworten schwach | Beim Indexieren fehlte Ollama oder das Embedding-Modell. „Komplett neu indexieren“. |
| Erste Frage hängt minutenlang | Einmaliger Download des Sortier-Modells (rund 540 MB). Abwarten. |

## Cloud-Import

| Problem | Ursache und Lösung |
|---|---|
| „0 importiert, 0 übersprungen, 0 Fehler“ | Sync-Daemon starten. |
| Anmelde-Link lädt nicht | Port `53682:53683` und Browser auf dem Docker-Rechner, siehe [Cloud-Import](Cloud-Import#google-drive-onedrive-dropbox). |
| WebDAV: Test OK, Downloads 404 | URL ohne Pfad, Pfad komplett ins Feld „Ordner / Pfad“. |

Nichts davon passt? Ein [Issue](https://github.com/web-dienste/AI-Paperless-Organizer/issues) mit Backend-Log und Paperless-Version hilft am meisten.
