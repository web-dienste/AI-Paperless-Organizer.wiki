# AI Paperless Organizer – Wiki

Der AI Paperless Organizer ist ein Begleit-Werkzeug für [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx). Er läuft neben Paperless, spricht nur über dessen API und hilft vor allem dabei, ein gewachsenes Archiv aufzuräumen.

> *English:* This wiki is in German. The app itself also runs in English (Settings → “Sprache / Language”). The [English README](https://github.com/web-dienste/AI-Paperless-Organizer/blob/main/README.en.md) gives an overview.

![Doppelte Korrespondenten zusammenführen](https://github.com/web-dienste/AI-Paperless-Organizer/raw/main/docs/demo-zusammenfuehren.gif)

## Was er kann

| Bereich | Kurz | Seite |
|---|---|---|
| Aufräumen | Doppelte Korrespondenten, Tags und Dokumenttypen finden und zusammenführen, Tag-Wizard | [Aufräumen](Aufräumen) |
| Klassifizierer | Titel, Tags, Korrespondent, Typ, Datum, Speicherpfad und Custom Fields per KI, von Hand oder im Hintergrund | [Klassifizierer](Klassifizierer) |
| OCR | Schlecht erkannte Scans mit lokalen Vision-Modellen neu einlesen, Modellvergleich | [OCR](OCR) |
| Dokumenten-Chat | Fragen an das Archiv, Antworten mit Quellen | [Dokumenten-Chat](Dokumenten-Chat) |
| Duplikate und Ballast | Gleiche und ähnliche Dokumente, doppelte Rechnungen, AGB und Co. | [Duplikate und Ballast](Duplikate-und-Ballast) |
| Cloud-Import | Google Drive, OneDrive, Dropbox, Nextcloud/WebDAV, lokaler Ordner | [Cloud-Import](Cloud-Import) |

## Erste Schritte

1. [Installation](Installation): Docker Compose, Ports, Datenordner
2. [KI einrichten](KI-einrichten): welche Funktion welche Einstellung nimmt und welche Ollama-Adresse im Container gilt
3. [Aufräumen](Aufräumen): der sinnvollste erste Durchlauf

Die Kurzfassung steht in der [Schritt-für-Schritt-Anleitung](https://github.com/web-dienste/AI-Paperless-Organizer/blob/main/docs/QUICKSTART.md). Das Wiki geht mehr ins Detail.

## Paperless-ngx 3 hat eigene KI – wozu dann der Organizer?

Seit Version 3 schlägt Paperless selbst Titel, Tags, Korrespondent, Typ, Speicherpfad und Datum vor, seit 3.1 auch automatisch per Workflow, und es gibt einen Dokumenten-Chat. Wer nur neue Dokumente einsortieren will, ist damit gut bedient: Es ist eingebaut, beachtet die Rechte jedes Benutzers und wird vom Kernteam gepflegt.

Der Organizer ergänzt das um Dinge, die Paperless (Stand 3.3) nicht kann:

- doppelte Korrespondenten, Tags und Dokumenttypen zusammenführen
- Tags in mehreren Schritten aufräumen
- Neu-OCR mit lokalen Vision-Modellen und ein Modellvergleich
- Custom Fields per KI füllen, eigene Prompts je Feld
- ähnliche Dokumente und doppelte Rechnungen finden
- Import aus Cloud-Speichern

## Wichtig vor dem Start

- **Backup von Paperless.** Der Organizer ändert und löscht Daten in deinem Archiv. Zusammenführen und Löschen lassen sich nicht zurücknehmen.
- **Nur im Heimnetz oder über VPN betreiben.** Die API des Organizers hat keine Anmeldung. Mehr unter [Sicherheit und Datenschutz](Sicherheit-und-Datenschutz).
- **Oberfläche auf Deutsch oder Englisch** (Einstellungen → „Sprache / Language“). Die Standard-Prompts sind deutsch.
- **Fertige Images nur für x86-64** (kein Raspberry Pi, kein ARM-NAS).

Bei Problemen: [Fehlerbehebung](Fehlerbehebung) und [FAQ](FAQ). Fehler gerne als [Issue](https://github.com/web-dienste/AI-Paperless-Organizer/issues) melden.
