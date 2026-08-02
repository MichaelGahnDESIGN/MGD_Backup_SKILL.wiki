## Befehlsreferenz

Alle elf Befehle, wie sie in `skill.yaml` (`commands:`) definiert und in `docs/wiki/02-befehlsreferenz.md` erläutert sind.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Das ist die vollständige, verbindliche Befehlsliste aus `skill.yaml`. Erfinde keine weiteren Slash-Befehle oder Flags, die hier nicht auftauchen — auch wenn Beispiele in `examples/` gelegentlich Varianten wie `/backup-godmode` (Kleinschreibung) zeigen (siehe Fallstrick unten).

### Anfänger-Befehle

**`/backup-install`** — Richtet Backup-Ordner und -System ein. Erstellt `~/.claude/backup/config.yaml`, `~/.claude/backup/metadata.json`, `~/.claude/backup/logs/` und das Backup-Zielverzeichnis. Interaktiv, keine Admin-Rechte nötig. Kann wiederholt ausgeführt werden.

**`/backup-info`** — Zeigt alle Backups mit Größe, Datum, SHA256, Herkunfts-Projekt und Git-Commit. Sortierung: neueste zuerst. `docs/wiki/02-befehlsreferenz.md` nennt zusätzlich die Optionen `--sort-size`, `--sort-date` und `--filter <typ>`.

**`/backup-test`** — Validiert SHA256-Hashing, Archiv-Struktur (tar/gzip/bzip2), Lesbarkeit und Metadaten-Konsistenz aller Backups. Warnt vor defekten Backups.

**`/backup-delete`** — Löscht alte Backups mit Aufbewahrungs-Logik: fragt „Wie viele Backups behalten?", löscht die ältesten zuerst, verifiziert vor dem Löschen, aktualisiert das Manifest. Interaktive Bestätigung erforderlich.

**`/backup-uninstall`** — Entfernt `~/.claude/backup/` (Konfiguration) und optional das Backup-Verzeichnis selbst.

> [!WARNING]
> **⚠️ FALLSTRICK** — `skill.yaml` markiert `/backup-uninstall` nicht als `dangerous`, die Hilfe im selben Dokument warnt aber ausdrücklich: „⚠️ DESTRUKTIV! Fragt nach Bestätigung. Backups können separat gespeichert sein." Vor dem Ausführen sicherstellen, dass wichtige Backups an einem anderen Ort liegen.

### Assistenten-Befehle

**`/backup-MASTER`** — Haupteinstieg für Nutzer (`is_main_assistant: true` in `skill.yaml`). Führt durch Hauptmenü, Projekt-/Zielauswahl, Konfiguration/Verifikation und Ausführung mit Status-Updates. Spricht Nutzersprache, keine technischen Details nötig.

**`/backup-Assistent`** — Wie `/backup-MASTER`, mit zusätzlichen Optionen: Snapshot-Einrichtung, geplante Backups, Cloud-Integration. Für Nutzer, die Automatisierung einrichten möchten.

### Fortgeschrittene Befehle

**`/backup-restore`** — Guided Restore: Backup auswählen, Zielort eingeben, Abhängigkeiten (git, npm, composer, flutter) berücksichtigen, verifizieren, mit Fortschritt wiederherstellen. Unterstützt lokal, Docker, Remote-Server.

**`/backup-cloud`** — Richtet Cloud-Backup ein (AWS S3, Azure, Google Cloud, u. a.). Details siehe [Cloud-Integration](Cloud-Integration.md).

**`/backup-Snapshot`** — Inkrementelles Backup: sichert nur neue/geänderte Dateien seit dem letzten Backup, referenziert das Basis-Backup, ist deutlich schneller und kleiner. Ideal für häufige Backups.

### Experten-Befehl

**`/backup-GODMODE`** — Erweiterte Befehle und Entwickler-Tools: Low-Level-Archiv-Optionen (tar/gzip/bzip2), rohes Scripting (Cron/systemd/launchd), eigene Filter, manuelle Encryption/Decryption, selektiver Restore einzelner Dateien, Metadaten-Bearbeitung, Backup-Reparatur.

> [!WARNING]
> **⚠️ FALLSTRICK** — `skill.yaml` markiert diesen Befehl explizit mit `dangerous: true`. Die zugehörige Hilfe endet mit: „Keine Sicherheitsgarantien. Nutzer trägt Verantwortung." `docs/wiki/02-befehlsreferenz.md` schreibt den Befehl in Beispielen klein (`/backup-godmode ...`), während `skill.yaml` ihn als `backup-GODMODE` (Großschreibung) definiert — das ist die einzige Stelle im Repo, an der ein Befehl in zwei Schreibweisen auftaucht.

### Vergleichstabelle

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Tabelle unverändert aus `docs/wiki/02-befehlsreferenz.md`. Spalten „Zeit", „Größe" und „Auto?" sind Einschätzungen aus der Dokumentation, keine gemessenen Werte.

| Befehl | Schwierigkeit | Zeit | Größe | Auto? |
|--------|--------------|------|-------|-------|
| `/backup-MASTER` | Anfänger | 5 min | Normal | Möglich |
| `/backup-install` | Anfänger | 2 min | — | — |
| `/backup-info` | Anfänger | 10 sec | — | — |
| `/backup-test` | Anfänger | 1 min | — | — |
| `/backup-delete` | Anfänger | 30 sec | — | — |
| `/backup-restore` | Fortgeschr. | 10 min | Normal | — |
| `/backup-cloud` | Fortgeschr. | 15 min | Normal | Möglich |
| `/backup-Snapshot` | Fortgeschr. | 2 min | Klein | Möglich |
| `/backup-Assistent` | Fortgeschr. | 10 min | — | — |
| `/backup-GODMODE` | Experte | Variabel | Variabel | Nein |
| `/backup-uninstall` | Anfänger | 5 sec | — | — |

Weiter zu [Konfiguration](Konfiguration.md) oder [Praxisbeispiele](Praxisbeispiele.md).
