# Cloud-Import

Holt Dokumente aus Google Drive, OneDrive, Dropbox, Nextcloud/WebDAV oder einem lokalen Ordner und lädt sie in Paperless hoch. Dafür braucht es keine KI, nur die Paperless-Verbindung.

Seitenleiste → **Cloud Sync / Import**.

## Grundablauf

1. „Quelle hinzufügen“ → Typ wählen, Namen vergeben → „Weiter“.
2. Verbindung einrichten (je nach Typ, siehe unten) → „Weiter“.
3. Import-Einstellungen: Abruf-Intervall (Standard 5 Minuten), „Nach Import“ (Standard „Quelldatei behalten“), optional Präfix für den Dateinamen, Tags, Korrespondent, Dokumenttyp → „Quelle anlegen“.
4. **Den Sync-Daemon starten:** In der Leiste „Sync-Daemon gestoppt“ auf **„Starten“** klicken. Solange er aus ist, importiert auch „Jetzt sync“ nichts („0 importiert, 0 übersprungen, 0 Fehler“).
5. Prüfen: Auf der Karte erscheint „N importiert“. Den Abschnitt „Import-Verlauf“ aufklappen (nach einem Neuladen der Seite): grüner Haken heißt angekommen, rotes Kreuz zeigt den Fehler.

**Testen:** Einen Test-Knopf gibt es erst beim Bearbeiten. Also Quelle anlegen → Stift-Symbol auf der Karte → „Weiter“ → „Verbindung testen“. Er prüft den gespeicherten Stand.

## Google Drive, OneDrive, Dropbox

Die Anmeldung läuft über rclone (im Image enthalten), ohne eigenen Entwickler-Zugang.

**Vorher in der Compose-Datei** beim Backend den Port eintragen und den Container neu erstellen:

```yaml
    ports:
      - "53682:53683"
```

Genau so, nicht `53682:53682`. Danach `docker compose up -d`.

Dann: Typ „Google Drive / OneDrive / Dropbox“ → Dienst wählen → „… verbinden“ → den angezeigten Link öffnen, anmelden, Zugriff erlauben (innerhalb von 5 Minuten) → im Organizer erscheint „Erfolgreich verbunden!“ → Ordner eintragen → weiter. Den Ordner-Browser („Durchsuchen“) gibt es erst nach dem Speichern über das Stift-Symbol.

**Der Browser muss auf dem Docker-Rechner laufen.** Der Anmelde-Link zeigt auf `http://127.0.0.1:53682/…`, also auf den Rechner, auf dem der Browser läuft. Läuft Docker auf einem Server oder NAS, entweder die Anmeldung dort im Browser machen oder vom eigenen Rechner einen Tunnel öffnen:

```bash
ssh -L 53682:localhost:53682 <server>
```

**OneDrive:** rclone braucht dort zusätzlich `drive_id` und `drive_type`. Scheitert der Test mit „unable to get drive_id and drive_type“: Stift-Symbol → „Weiter“ → „Erweitert“ → im Textfeld `drive_id = …` und `drive_type = personal` (bzw. `business`) ergänzen → speichern. (Aus dem Code abgeleitet, noch nicht mit einem echten OneDrive geprüft.)

## Nextcloud / WebDAV

**Wichtig, abweichend vom Hinweis im Dialog:**

| Feld | Eintragen |
|---|---|
| WebDAV-URL | **nur** Adresse ohne Pfad, z. B. `https://cloud.example.com` |
| Ordner / Pfad | der ganze Pfad, z. B. `/remote.php/dav/files/BENUTZERNAME/Scans` |

Mit der Schreibweise aus dem Dialog-Hinweis meldet der Test „Verbindung OK“, aber jeder Download endet mit „404“.

- Selbstsignierte Zertifikate funktionieren.
- `localhost` geht nicht, wenn Nextcloud auf demselben Rechner läuft; LAN-IP oder Namen eintragen.
- **Beim Bearbeiten das Passwort neu eintippen.** Das Feld ist leer („(unverändert)“), und „Speichern“ überschreibt das gespeicherte Passwort sonst mit leer. Nur zum Testen den Dialog mit „Abbrechen“ verlassen.
- Dateinamen mit Leerzeichen oder Umlauten kommen als `%20` bzw. `%C3%A4` in Paperless an.

## Lokaler Ordner

„Lokaler Pfad“ ist ein Pfad **im Container**. Ohne Zusatz ist nur der Datenordner eingebunden:

1. Auf dem Host im Datenordner einen Unterordner `scan-input` anlegen (`./data/scan-input` bzw. beim Selbstbau `./backend/data/scan-input`).
2. Als Pfad `/app/data/scan-input` eintragen.

Für einen anderen Ordner, etwa eine NAS-Freigabe, ein zusätzliches Volume in der Compose-Datei eintragen und den Container neu erstellen.

## Was importiert wird

- Nur Dateien **direkt im angegebenen Ordner**, keine Unterordner. Für weitere Ordner je eine eigene Quelle anlegen.
- Nur diese Endungen: pdf, png, jpg, jpeg, tiff, tif, heic, docx, doc, odt, txt, eml.
- Als schon importiert gilt eine Datei, wenn es für diese Quelle und diesen Pfad einen erfolgreichen Eintrag im Verlauf gibt. Eine geänderte Datei mit gleichem Namen wird nicht erneut geholt; nach Löschen und Neuanlegen einer Quelle dagegen alles noch einmal. Quellen deshalb bearbeiten statt neu anlegen.

## „Quelldatei löschen“

Erst einschalten, wenn der Import sicher klappt. Gelöscht wird, sobald Paperless den Upload angenommen hat. Lehnt Paperless das Dokument danach ab (etwa als Duplikat), ist die Datei trotzdem weg.

## Pausieren

„Stoppen“ hält den Daemon nur bis zum nächsten Neustart an; danach läuft er wieder, sobald eine Quelle aktiv ist. Dauerhaft pausieren: Stift-Symbol → „Quelle aktiviert“ auf „Deaktiviert“ → „Speichern“.

## Typische Probleme

| Problem | Ursache und Lösung |
|---|---|
| „0 importiert, 0 übersprungen, 0 Fehler“ | Sync-Daemon läuft nicht. „Starten“, dann erneut „Jetzt sync“. |
| Anmelde-Link: „Verbindung abgelehnt“ | Port `53682:53683` fehlt oder der Browser läuft nicht auf dem Docker-Rechner. |
| WebDAV-Test OK, aber Downloads mit 404 | Pfad doppelt. URL ohne Pfad, Pfad komplett ins Feld „Ordner / Pfad“. |
| Nach dem Bearbeiten lehnt der Server die Anmeldung ab | Passwort wurde beim Speichern geleert. Neu eintippen. |
| „Lokaler Pfad nicht gefunden“ | Ordner existiert im Container nicht, siehe oben. |
| Fehler „301 Moved Permanently“ beim Upload | Die Paperless-URL leitet weiter. Die endgültige Adresse (meist `https://…`) eintragen. |
| Karte grün „Bereit“, aber nichts kommt an | Fehler einzelner Dateien stehen nur im Import-Verlauf. Aufklappen, Seite neu laden. |
| Zeiten liegen 1 bis 2 Stunden zurück | Die Zeiten sind UTC. |
| ARM-Rechner: Google Drive und Co. gehen nicht | rclone ist im Image nur für x86-64 enthalten. WebDAV und lokale Ordner gehen ohne rclone. |
