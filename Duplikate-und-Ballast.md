# Duplikate und Ballast

Zwei Werkzeuge unter Seitenleiste → **Aufräumen**: „Duplikate finden“ und „Unerwünschte Dokumente“.

## Duplikate finden

Drei Suchmodi, einzeln oder zusammen:

| Modus | findet | braucht |
|---|---|---|
| Exakte Duplikate | identische Dateien (gleiche Prüfsumme) | nichts, dauert Sekunden |
| Ähnliche Dokumente | inhaltlich sehr ähnliche Dokumente | den Index des [Dokumenten-Chats](Dokumenten-Chat) |
| Doppelte Rechnungen | gleiche Rechnungsnummer **und** gleicher Betrag | Ollama, dauert rund 3 Sekunden pro Rechnung |

So gehst du vor:

1. Modi anhaken, bei „Ähnliche Dokumente“ die **Ähnlichkeits-Schwelle** wählen (Standard 92 %; näher an 100 % = weniger, aber sicherere Treffer).
2. „Scan starten“. Der Scan läuft im Hintergrund mit Fortschrittsanzeige.
3. Ergebnisse in den Tabs „Exakt“, „Ähnlich“, „Rechnungen“. Je Dokument „In Paperless öffnen“ und **dort** entscheiden. Der Organizer löscht hier nichts.

Gut zu wissen:

- **Ähnliche Dokumente** ist ausgegraut („RAG-Index benötigt“), solange der Chat-Index fehlt. Erst unter Dokumenten-Chat indexieren.
- Serienbriefe und Monatsrechnungen landen schnell in großen Gruppen. Dann die Schwelle höher setzen.
- **Doppelte Rechnungen** prüft nur Dokumente, deren Dokumenttyp genau „Rechnung“ oder „Invoice“ heißt. Vorher die Typen beim [Aufräumen](Aufräumen) vereinheitlichen. Benutzt werden Modell und Ollama-Adresse des Dokumenten-Chats, nicht der aktive Anbieter; dabei gehen die ersten 3.000 Zeichen jeder Rechnung an Ollama.
- Die Ergebnisse liegen nur im Arbeitsspeicher. Nach einem Seitenwechsel sind sie weg, also auf der Seite bleiben und direkt abarbeiten. Ein erneuter Scan geht schneller, weil die Rechnungsdaten zwischengespeichert sind.
- „Kein Duplikat“ blendet eine Gruppe aus. Beim nächsten Scan kann sie wieder auftauchen.

Paperless-ngx erkennt exakte Duplikate seit Version 3 selbst (Reiter „Duplikate“ am Dokument, seit 3.2 auch als Filter). Ähnliche Dokumente und doppelte Rechnungen findet nur der Organizer.

## Unerwünschte Dokumente

Findet Dokumente, die meist nicht ins Archiv gehören: AGB, Datenschutzerklärungen, Nutzungsbedingungen. Ohne KI, über eine Phrasensuche im Titel.

1. Karte „Suchbegriffe“: Vorbelegt sind „Allgemeine Geschäftsbedingungen“, „Datenschutzerklärung“, „Nutzungsbedingungen“, „Cookie-Richtlinie“ und eine Begriffsliste „Hohe Sicherheit“. Eigene Begriffe hinzufügen oder entfernen.
2. Die Kästchen **„Im Inhalt suchen“** und **„Hohe Sicherheit“** zunächst aus lassen.
3. „Scannen“. Die Treffer erscheinen als Karten mit Vorschau, Titel, ID und Datum.
4. Karten einzeln anklicken, Zweifelsfälle über die ID in Paperless ansehen.
5. „Löschen ({n})“ → „Ja, löschen“. Das löscht in Paperless.

Gut zu wissen:

- **„Im Inhalt suchen“** sucht die Phrase im ganzen Text statt nur im Titel. Das bringt deutlich mehr und unschärfere Treffer, etwa jede Rechnung mit einem AGB-Hinweis im Kleingedruckten.
- **„Hohe Sicherheit“** (das Kästchen) wählt nach dem Scan **alle** Treffer aus, nicht nur die der gleichnamigen Liste.
- Höchstens 100 Treffer pro Scan. Danach erneut scannen.
- Die eigenen Begriffe werden nur im Browser gespeichert. In einem anderen Browser fehlen sie. Begriffe ohne Komma anlegen.
- Ob gelöschte Dokumente im Papierkorb von Paperless landen, entscheidet Paperless. Sicherheitshalber als endgültig behandeln und vorher ein Backup machen.
