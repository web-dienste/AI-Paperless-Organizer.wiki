# FAQ

**Paperless-ngx 3 hat doch eigene KI. Brauche ich das noch?**
Für Vorschläge zu Titel, Tags, Korrespondent und Typ bei neuen Dokumenten reicht die eingebaute KI, und sie wird vom Kernteam gepflegt. Der Organizer ist für das Drumherum: doppelte Korrespondenten, Tags und Typen zusammenführen, Tag-Wizard, Neu-OCR mit lokalen Vision-Modellen, Custom Fields mit eigenen Prompts, doppelte Rechnungen, Cloud-Import. Beides lässt sich kombinieren; dann den Klassifizierer des Organizers nicht parallel zum Paperless-Workflow „Apply AI Suggestions“ automatisch schreiben lassen.

**Welche Paperless-Versionen gehen?**
2.x und 3.x. Zuletzt lesend und schreibend geprüft gegen 3.3.1.

**Läuft das komplett lokal?**
Ja, mit Ollama verlässt kein Dokument dein Netz. Cloud-Anbieter sind optional. Was dann wohin geht, steht unter [Sicherheit und Datenschutz](Sicherheit-und-Datenschutz). Einmalig lädt das Backend beim ersten Chat ein Modell von Hugging Face, und die Oberfläche holt ihre Schriften von Google Fonts.

**Welche Hardware brauche ich?**
Der Organizer selbst läuft auf jedem x86-64-Rechner mit Docker, er ist auf 3 GB Arbeitsspeicher begrenzt. Die KI braucht mehr: Für Ollama ist ein Rechner mit Grafikkarte sinnvoll, etwa 4 bis 8 GB Grafikspeicher für die empfohlenen Modelle. Ollama darf auf einem anderen Rechner laufen, zum Beispiel einem Notebook, das nicht immer an ist.

**Läuft das auf meinem NAS?**
Der Organizer ja, wenn das NAS einen x86-Prozessor hat und Docker kann. Das Sprachmodell realistisch nicht; dafür Ollama auf einem anderen Rechner oder einen Cloud-Anbieter nehmen.

**Raspberry Pi, Apple Silicon, ARM?**
Fertige Images gibt es nur für x86-64. Selbst bauen geht, dann fehlt aber der Import aus Google Drive, OneDrive und Dropbox.

**Wie lange dauert das?**
Richtwerte aus dem Eigenbetrieb mit Ollama auf einem Notebook: Klassifizieren rund 24 Sekunden pro Dokument mit `qwen3.5:4b`; Aufräum-Analyse von 200 Namen rund 45 Sekunden mit `qwen3.5:9b`. Große Läufe am besten über Nacht.

**Was kostet das?**
Mit Ollama nichts außer Strom. Mit Cloud-Anbietern zeigen Klassifizierer-Verlauf und Benchmark die geschätzten Kosten. Für den API-Key beim Anbieter ein Ausgabenlimit setzen.

**Kann ich Änderungen rückgängig machen?**
Nein. Zusammenführen, Löschen und Klassifizieren schreiben direkt nach Paperless. Deshalb vorher ein Backup von Paperless, und neue Funktionen erst an wenigen Dokumenten ausprobieren.

**Gibt es eine englische Oberfläche?**
Ja. In den Einstellungen ganz oben „Sprache / Language“ auf English stellen. Das gilt für die ganze Installation, auch für Hintergrund-Jobs wie den Watchdog. Begründungen, Chat-Antworten und Meldungen kommen dann auf Englisch. Titel und Zusammenfassungen schreibt der Klassifizierer weiter in der Sprache des Dokuments, die Standard-Prompts sind deutsch. Wer für deutsche Dokumente englische Titel will, passt die Prompts des Klassifizierers je Feld an.

**Hat der Organizer eine Anmeldung?**
Nein. Das optionale Passwort sperrt nur die Oberfläche. Nur im Heimnetz oder über VPN betreiben.

**Mehrere Paperless-Benutzer?**
Der Organizer arbeitet mit einem einzigen Paperless-Token und sieht, was dieser Benutzer sieht. Rechte pro Person gibt es im Organizer nicht.

**Wer steckt dahinter?**
Ein Ein-Personen-Projekt in der Freizeit, MIT-Lizenz, ohne Bezahlversion, täglich am eigenen Archiv mit gut 5.000 Dokumenten im Einsatz. Hört das Projekt irgendwann auf, bleibt dein Archiv, wie es ist: Alles, was der Organizer schreibt, sind normale Paperless-Metadaten.

**Wo melde ich Fehler oder Wünsche?**
Als [Issue auf GitHub](https://github.com/web-dienste/AI-Paperless-Organizer/issues), am besten mit Backend-Log (`docker compose logs --tail 200 backend`) und Paperless-Version.
