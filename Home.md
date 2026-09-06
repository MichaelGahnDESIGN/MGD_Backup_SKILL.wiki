## MGD Backup-Skill

Ein universeller Backup-Skill für **Claude Code**, **ChatGPT Codex** und andere KI-Assistenten. Er sichert lokale Projekte, Docker-Container, Live-Server und Cloud-Systeme über eine einheitliche Sammlung von Slash-Befehlen — mit Secrets-Filterung, SHA256-Integritätsprüfung und optionaler Verschlüsselung.

Unterstützte Ziele laut `skill.yaml`: Lokal, SMB/NAS, Docker, AWS S3, Azure Blob Storage, Google Cloud Storage.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Dieses Repository ist kein fertiges Programm, sondern eine Skill-Definition: `skill.yaml` beschreibt Befehle, Konfigurationsschema und Sicherheitsregeln, die Markdown-Dateien liefern die Anleitungen dazu. Es gibt keine Shell-Skripte oder ausführbaren Dateien im Repo — ein KI-Assistent (Claude Code, ChatGPT Codex) führt die eigentlichen Bash-Befehle (`tar`, `curl`, `git` …) zur Laufzeit aus, gesteuert durch diese Dokumente.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Einstieg für einen neuen Nutzer: zuerst `/backup-install` (einmalig, richtet Verzeichnisse und Konfiguration ein), danach `/backup-MASTER` (Haupt-Assistent für alle Backup-Aufgaben) oder `/backup-info` zur Übersicht bestehender Backups. Nutze ausschließlich die elf in `skill.yaml` definierten Befehle — siehe [Befehlsreferenz](Befehlsreferenz.md).

> [!WARNING]
> **⚠️ FALLSTRICK** — Der Befehl `/backup-quick`, der in `docs/wiki/01-anfaengerleitfaden.md` als schnellerer Alternativweg angedeutet wird, existiert nicht. Die Datei kommentiert ihn ausdrücklich als „Noch nicht implementiert in dieser Basis-Version". Verlasse dich nur auf Befehle, die in `skill.yaml` unter `commands:` stehen.

### Die elf Befehle im Überblick

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Diese Tabelle stammt aus der README und `skill.yaml` (`effort`-Feld). Schlage einem Nutzer je nach Erfahrungsstand die passende Einstiegsstufe vor.

| Befehl | Funktion | Schwierigkeit |
|--------|----------|---------------|
| `/backup-install` | Richtet Backup-Ordner und -System ein | Anfänger |
| `/backup-info` | Zeigt alle Backups mit Metadaten | Anfänger |
| `/backup-test` | Überprüft alle Backups auf Integrität | Anfänger |
| `/backup-delete` | Löscht alte Backups (mit Aufbewahrung) | Anfänger |
| `/backup-uninstall` | Deinstalliert das Backup-System sauber | Anfänger |
| `/backup-MASTER` | Intelligenter Assistent für alle Backup-Vorgänge | Anfänger |
| `/backup-restore` | Assistent zum Wiederherstellen | Fortgeschritten |
| `/backup-cloud` | Richtet Cloud-Backup ein (AWS S3, Azure, GCP, …) | Fortgeschritten |
| `/backup-Snapshot` | Sichert nur neue/geänderte Dateien | Fortgeschritten |
| `/backup-Assistent` | Interaktiver Assistent mit erweiterten Optionen | Fortgeschritten |
| `/backup-GODMODE` | Erweiterte Befehle und Entwickler-Tools (`dangerous: true`) | Experte |

### Seiten in diesem Wiki

| Seite | Inhalt |
|---|---|
| [Schnellstart](Schnellstart.md) | Installation und erstes Backup |
| [Befehlsreferenz](Befehlsreferenz.md) | Alle elf Befehle im Detail |
| [Konfiguration](Konfiguration.md) | `skill.yaml`-Konfigurationsschema |
| [Cloud-Integration](Cloud-Integration.md) | AWS S3, Azure, Google Cloud und weitere Anbieter |
| [Sicherheit](Sicherheit.md) | Secrets-Filterung, Verschlüsselung, Meldeweg für Sicherheitsprobleme |
| [Praxisbeispiele](Praxisbeispiele.md) | Flutter, Node.js, Django, Website, Docker, Multi-Projekt |
| [Fehlerbehebung](Fehlerbehebung.md) | Häufige Fehler und FAQ |
| [Mitwirken](Mitwirken.md) | Bugs melden, Beiträge einreichen, Style-Guide |

### Verwandte MGD-Projekte

Aus der README:

| Projekt | Beschreibung |
|---------|-------------|
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | Abschluss- und Aufräum-Workflow |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | Software-Update-Systeme planen und implementieren |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | Release, Sync, Backup und Wissensdokumentation |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | Projektvorlage für KI-Agenten |

→ Alle öffentlichen Projekte: [github.com/MichaelGahnDESIGN](https://github.com/MichaelGahnDESIGN)

Lizenz: MIT (siehe `LICENSE` im Repository).
