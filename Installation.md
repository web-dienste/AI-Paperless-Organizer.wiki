# Installation

## Voraussetzungen

- **Paperless-ngx** 2.x oder 3.x mit API-Token. Den Token findest du in Paperless oben rechts unter deinem Benutzer → „Mein Profil“.
- **Docker mit Compose** auf einem x86-64-Rechner. Die fertigen Images gibt es nur für `linux/amd64`.
- **Eine KI:** [Ollama](https://ollama.com) auf einem Rechner mit Grafikkarte (darf ein anderer sein als der Docker-Host) oder ein API-Key eines Cloud-Anbieters. Siehe [KI einrichten](KI-einrichten).
- **Ein Backup von Paperless.**

## Mit fertigen Images (empfohlen)

```yaml
# docker-compose.yml
services:
  backend:
    image: webdienste/ai-paperless-organizer:backend-latest
    volumes:
      - ./data:/app/data
    extra_hosts:
      - "host.docker.internal:host-gateway"   # Linux: damit der Container den Docker-Host erreicht
    restart: unless-stopped
    mem_limit: 3g

  frontend:
    image: webdienste/ai-paperless-organizer:frontend-latest
    ports:
      - "3001:80"
    depends_on:
      - backend
    restart: unless-stopped
```

```bash
docker compose up -d
```

Danach ist die Oberfläche unter `http://<dein-server>:3001` erreichbar. Gegenprobe: `http://<dein-server>:3001/api/health` liefert `{"status":"healthy", …}`.

Worauf es ankommt:

- **Die Dienste müssen `backend` und `frontend` heißen.** Der nginx im Frontend leitet `/api` fest an `backend:8000` weiter. Wer die Container einzeln anlegt (Portainer, Unraid), muss das beachten.
- **Das Backend braucht keinen eigenen Port.** Die Oberfläche und die API laufen über den Frontend-Port. Das Beispiel in der README veröffentlicht zusätzlich Port 8000; das ist unnötig und stößt mit Paperless zusammen, wenn es auf demselben Rechner läuft (Paperless nutzt ebenfalls 8000).
- **`extra_hosts`** braucht es nur unter Linux, wenn Ollama oder Paperless auf demselben Rechner wie Docker laufen. Docker Desktop (Windows, macOS) kennt `host.docker.internal` von selbst.
- **Nur für Google Drive, OneDrive, Dropbox** kommt beim Backend `ports: ["53682:53683"]` dazu, siehe [Cloud-Import](Cloud-Import).

## Selbst bauen

```bash
git clone https://github.com/web-dienste/AI-Paperless-Organizer.git
cd AI-Paperless-Organizer
docker compose up -d --build
```

Hier gilt die `docker-compose.yml` aus dem Repo:

| | Fertige Images (Beispiel oben) | Selbst gebaut |
|---|---|---|
| Oberfläche | Port 3001 | Port **8088** |
| Backend direkt | nicht veröffentlicht | Port 8081 |
| Datenordner auf dem Host | `./data` | `./backend/data` |

Die Paketversionen sind über `backend/constraints.txt` festgeschrieben. Ein Build heute ergibt also dasselbe wie ein Build in einem halben Jahr.

## Paperless verbinden

**Einstellungen → Paperless-ngx Verbindung**: „Paperless URL“ und „API Token“ eintragen, dann „Speichern & Testen“. Anschließend die Seite neu laden; oben links muss „Paperless verbunden“ stehen.

- Die URL **ohne** `/api` eintragen.
- Die Adresse wird doppelt benutzt: vom Container für die API und von deinem Browser für Vorschaubilder und Links. Nimm deshalb eine Adresse, die beide erreichen, also LAN-IP oder Domain (`http://192.168.x.y:8000`, `https://paperless.example.com`). `localhost` und `host.docker.internal` funktionieren nur für eine der beiden Seiten.
- Leitet die Adresse weiter (etwa http → https), trag gleich die Zieladresse ein. Der Upload beim [Cloud-Import](Cloud-Import) folgt keinen Weiterleitungen.
- Selbstsignierte Zertifikate sind kein Problem, das Zertifikat wird nicht geprüft.
- „Verbindung erfolgreich!“ allein heißt noch nicht, dass der Token stimmt. Maßgeblich ist „Paperless verbunden“ oben links nach dem Neuladen.

## Was im Datenordner liegt

Alles, was der Organizer speichert, liegt im Datenordner (im Container `/app/data`):

| Datei / Ordner | Inhalt | Ersetzbar? |
|---|---|---|
| `organizer.db` | alle Einstellungen, Verläufe, Chats, **Paperless-Token und API-Keys im Klartext** | nein |
| `ocr_*.json` | OCR-Einstellungen, Prüfliste, Fehler- und Ignorier-Liste | nein |
| `rclone/` | Zugangsdaten der Cloud-Quellen | neu verbinden |
| `chromadb/`, `bm25_index.pkl` | Suchindex des Dokumenten-Chats | neu indexieren |
| `hf_cache/` | Sortier-Modell des Chats (rund 540 MB, wird beim ersten Chat geladen) | wird neu geladen |

## Backup und Update

**Backup:** Backend stoppen (`docker compose stop backend`), den Datenordner kopieren, Backend wieder starten. Die Kopie enthält Zugangsdaten, also sicher aufbewahren.

**Update mit fertigen Images:**

```bash
docker compose pull
docker compose up -d
```

**Update beim Selbstbau:**

```bash
git pull
docker compose up -d --build
```

Fehlende Datenbankspalten legt das Backend beim Start selbst an. Ein Zurück auf eine ältere Version ist nicht vorgesehen, deshalb vorher den Datenordner sichern.

## Ressourcen

- Backend-Image rund 2 GB, Frontend unter 100 MB.
- Das Backend ist im Beispiel auf 3 GB Arbeitsspeicher begrenzt; im Leerlauf braucht es deutlich weniger.
- Die KI selbst läuft in Ollama, nicht im Organizer. Wie schnell es geht, hängt vom Ollama-Rechner ab. Richtwert aus dem Eigenbetrieb: rund 24 Sekunden pro Dokument beim Klassifizieren mit `qwen3.5:4b`, Ollama auf einem Notebook.

Weiter mit [KI einrichten](KI-einrichten).
