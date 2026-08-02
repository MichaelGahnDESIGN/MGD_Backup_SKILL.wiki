## Schnellstart

Installation und erstes Backup, zusammengestellt aus der README und `docs/wiki/01-anfaengerleitfaden.md`.

### Voraussetzungen

Laut README und `skill.yaml` (`requirements:`):

- Claude Code (v1.0+) oder ChatGPT Codex
- Bash/Zsh (macOS/Linux) — für Windows nennt der Anfängerleitfaden PowerShell als Alternative
- `tar`/`gzip`/`bzip2` für Kompression
- `curl` oder `aws-cli` für Cloud-Backups (optional)
- mindestens 100 MB freier Speicherplatz für Backups

### Schritt 1: Skill aktivieren

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Zwei dokumentierte Wege, den Skill lokal verfügbar zu machen:
>
> ```bash
> # Skill-Verzeichnis klonen
> git clone https://github.com/MichaelGahnDESIGN/MGD-Backup-Skill.git ~/.claude/skills/backup
> ```
>
> Oder manuell in Claude Code: Settings → Skills → „MGD-Backup-Skill" → Enable.
> `docs/wiki/01-anfaengerleitfaden.md` nennt zusätzlich `claude config add-skill <repo-url>` als CLI-Befehl.

### Schritt 2: System einrichten

```bash
/backup-install
```

Interaktive Fragen laut `docs/wiki/01-anfaengerleitfaden.md`:

1. **Backup-Verzeichnis** — Standard: `~/.claude/backups`
2. **Aufbewahrung** — Standard: 30 Tage
3. **Kompression** — Standard: bzip2

`skill.yaml` beschreibt, was dabei entsteht: `~/.claude/backup/config.yaml` (Konfiguration), `~/.claude/backup/metadata.json` (Backup-Registry), `~/.claude/backup/logs/` sowie das eigentliche Backup-Zielverzeichnis. `/backup-install` kann laut `docs/wiki/02-befehlsreferenz.md` jederzeit erneut ausgeführt werden, ohne bestehende Daten zu überschreiben.

### Schritt 3: Erstes Backup erstellen

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Empfohlener Ablauf für einen Erstnutzer, direkt aus dem Anfängerleitfaden:
>
> ```
> /backup-MASTER
> → „Backup erstellen" wählen
> → „Lokales Projekt" wählen
> → Projektverzeichnis wählen (z. B. ~/Projects/my-app)
> ```
>
> Das System zeigt danach eine Vorschau (welche Dateien, welche Größe), fragt nach Bestätigung, erstellt das Backup mit SHA256-Verifikation und meldet den finalen Status.

### Schritt 4: Backups ansehen und prüfen

```bash
/backup-info   # Liste aller Backups mit Größe, Datum, SHA256, Projekt
/backup-test   # Integritätsprüfung aller Backups
```

> [!WARNING]
> **⚠️ FALLSTRICK** — `docs/wiki/01-anfaengerleitfaden.md` beschreibt unter „Option B: Direkt" einen schnelleren Weg ohne Assistent (`/backup-quick /path/to/project`), kommentiert diesen Befehl aber selbst als „Noch nicht implementiert in dieser Basis-Version". Er taucht auch nicht in `skill.yaml` auf. Für einen Erstnutzer bleibt `/backup-MASTER` der einzige dokumentierte Weg zum ersten Backup.

### Nächste Schritte

- [Befehlsreferenz](Befehlsreferenz.md) — alle elf Befehle im Detail
- [Konfiguration](Konfiguration.md) — Backup-Verzeichnis, Aufbewahrung, Kompression anpassen
- [Sicherheit](Sicherheit.md) — welche Dateien automatisch ausgeschlossen werden

Fragen oder Probleme? [GitHub Issues](https://github.com/MichaelGahnDESIGN/MGD-Backup-Skill/issues).
