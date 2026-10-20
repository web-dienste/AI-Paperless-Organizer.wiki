# Sicherheit und Datenschutz

## Zugriff

- **Die API des Organizers hat keine Anmeldung.** Wer den Port erreicht, kann Einstellungen ändern und über den gespeicherten Paperless-Token Dokumente in Paperless ändern oder löschen lassen.
- Der **„Passwort-Schutz“** unter Einstellungen → „App-Einstellungen“ sperrt nur die Oberfläche im Browser. Die API bleibt offen.
- Deshalb: **nur im Heimnetz oder über VPN betreiben**, nie direkt aus dem Internet erreichbar machen. Wer von außen zugreifen will, setzt einen Reverse-Proxy mit eigener Anmeldung davor und bindet den Port nur an `127.0.0.1`.
- Für den Paperless-Token am besten ein eigenes Paperless-Konto mit nur den nötigen Rechten anlegen.
- Die Chat-Schnittstelle für externe Programme (`/api/rag/chat`, `/api/rag/search`) prüft einen API-Key nur, wenn einer mitgeschickt wird. Anfragen ohne Key gehen durch.

**Passwort vergessen?** Nichts löschen, sondern:

```bash
curl -X DELETE http://<dein-server>:3001/api/settings/app/password
```

## Gespeicherte Zugangsdaten

Im Datenordner (`organizer.db`, `rclone/`) liegen im Klartext: Paperless-Token, API-Keys der KI-Anbieter, WebDAV-Passwörter und die Tokens der Cloud-Quellen. Die Oberfläche zeigt Schlüssel nur maskiert (`***`), die Dateien selbst aber nicht. Backups des Datenordners entsprechend schützen.

## Was an die KI geht

Mit **Ollama** bleibt alles in deinem Netz. Mit einem **Cloud-Anbieter** geht je Funktion Folgendes an ihn:

| Funktion | an die KI geht |
|---|---|
| Aufräumen (Korrespondenten, Typen, Tags) | nur die Namen |
| Tag-Wizard, Schritt „Unsinnige Tags“ | Tag-Namen und Anzahl der Dokumente |
| Tag-Wizard, Schritte 4 und 5 | Tag-Namen und alle Korrespondenten- bzw. Typ-Namen |
| Klassifizierer | der Text des Dokuments (bis zu 10.000 Zeichen mit Ollama, 15.000 mit OpenAI) |
| Dokumenten-Chat (nur Antwort per OpenAI möglich) | Frage, bisheriger Chat-Verlauf und die gefundenen Textstellen |
| OCR mit Mistral | die komplette PDF-Datei |
| OCR-Qualitätsbewertung | die erkannten Texte der verglichenen Modelle |
| Doppelte Rechnungen | die ersten 3.000 Zeichen jeder Rechnung, immer an Ollama |

Der Dialog vor einer Aufräum-Analyse weist darauf hin, wenn der aktive Anbieter nicht Ollama ist.

## Verbindungen nach außen

Neben deinem Paperless und deiner KI baut der Organizer diese Verbindungen auf:

- **Hugging Face**, einmalig beim ersten Chat: Download des Sortier-Modells (rund 540 MB).
- **Google Fonts**: Die Oberfläche lädt ihre Schriften von dort.
- **Cloud-Speicher**, die du beim [Cloud-Import](Cloud-Import) einrichtest.
- Die eingebaute Suchdatenbank ChromaDB versucht, anonyme Nutzungsdaten zu senden. In der aktuellen Version scheitert das an einer Bibliotheks-Unverträglichkeit, es geht also nichts raus. Ausdrücklich abgeschaltet ist es noch nicht.

## Was der Organizer in Paperless ändert

- **Klassifizierer:** Titel, Tags, Korrespondent, Typ, Datum, Speicherpfad, Custom Fields. Legt bei Bedarf Korrespondenten und (je nach Einstellung) Tags an.
- **Aufräumen:** hängt Dokumente um und löscht die zusammengeführten Einträge.
- **OCR:** ersetzt den Text des Dokuments und setzt die OCR-Tags.
- **Unerwünschte Dokumente:** löscht Dokumente.
- **Cloud-Import:** lädt Dokumente hoch.

Rückgängig machen lässt sich nichts davon im Organizer. Vor dem ersten Einsatz ein Backup von Paperless anlegen.
