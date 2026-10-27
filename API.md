# API für eigene Programme

Über die REST-API lassen sich Dokumenten-Chat, Suche und der Abgleich von Bank-Buchungen aus eigener Software nutzen. API-Keys erzeugst du unter **Einstellungen → „Externe API (RAG Chat)“**. Alle Endpunkte kannst du in der Swagger UI unter `http://<dein-server>:3001/docs` direkt im Browser ausprobieren: Endpunkt anklicken, „Try it out“, API-Key eintragen, absenden.

> **Achtung:** Die Chat-Schnittstelle nimmt auch Anfragen ohne Key an. Den Organizer deshalb nur im Heimnetz oder per VPN betreiben. Mehr unter [Sicherheit und Datenschutz](Sicherheit-und-Datenschutz).

## Was die API kann

- **Chat:** Fragen zu deinen Dokumenten stellen, die KI antwortet mit Quellenangaben.
- **Suche:** semantische Dokumentensuche, findet Bedeutung statt nur Stichworte.
- **Sitzungen:** Chat-Verläufe werden gespeichert und lassen sich abrufen.
- **Transaktions-Abgleich:** eine Bank- oder PayPal-Buchung dem passenden Beleg in Paperless zuordnen, etwa für die Buchhaltung.

## Anmeldung

Den API-Key als Bearer-Token im Authorization-Header mitschicken:

```
Authorization: Bearer po_dein_api_key
```

## Chat (Streaming)

```
POST /api/rag/chat
Content-Type: application/json
Authorization: Bearer po_dein_api_key

{
  "question": "Welche Rechnungen habe ich von Vodafone?",
  "session_id": null,
  "filters": {
    "correspondent_id": null,
    "document_type_id": null,
    "tags": null
  }
}
```

Antwort: Server-Sent Events (SSE) mit dem Text der Antwort Stück für Stück und den Quellenangaben.

## Suche

```
POST /api/rag/search
Content-Type: application/json
Authorization: Bearer po_dein_api_key

{
  "query": "Mietvertrag",
  "limit": 5
}
```

Antwort: JSON mit den passenden Dokumenten, Bewertung und Textausschnitten.

## Transaktions-Abgleich

Sucht zu einer Bank- oder PayPal-Buchung die passenden Paperless-Dokumente. Bewertet werden Rechnungsnummer, Betrag, IBAN, Datum, Kundenname und Volltext. Zurück kommen die drei besten Treffer mit einer Bewertung von 0 bis 100 %.

```
POST /api/match/transaction
Content-Type: application/json
Authorization: Bearer po_dein_api_key

{
  "transaction": {
    "amount": 41.22,
    "date": "2025-11-10",
    "description": "Domain renewal",
    "customer": "TLD Registrar Ltd",
    "iban": "DE...",
    "bookingNumber": "WEB-2025-0058",
    "paypalTransactionId": "1048329975057"
  },
  "options": {
    "dateWindowDays": 7,
    "amountToleranceEur": 0.5,
    "amountTolerancePercent": 0,
    "fuzzyThreshold": 75,
    "limit": 3
  }
}
```

Antwort: `matches[]` mit `documentId`, `score`, `confidence` (high/medium/low) und `matchedOn[]`, also welches Feld wie viel zur Bewertung beigetragen hat.

## Weitere Endpunkte

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/rag/sessions` | alle Chat-Sitzungen auflisten |
| GET | `/api/rag/sessions/:id` | eine Sitzung mit Nachrichten |
| DELETE | `/api/rag/sessions/:id` | Sitzung löschen |
| POST | `/api/rag/index/start` | Indexierung starten |
| GET | `/api/rag/index/status` | Stand der Indexierung |
| GET | `/api/rag/config` | Chat-Einstellungen |
| GET | `/api/match/health` | Zustand der Abgleich-API |
| GET | `/api/match/log` | die letzten 30 Abgleich-Anfragen |
