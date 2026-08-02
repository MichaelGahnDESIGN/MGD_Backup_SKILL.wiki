## Mitwirken

Aus `CONTRIBUTING.md`, ergänzt um `SECURITY.md` und `CHANGELOG.md`.

### Bugs melden

Über ein [Issue](https://github.com/MichaelGahnDESIGN/MGD-Backup-Skill/issues) mit: was gemacht wurde, was schiefging, Betriebssystem und Bash-Version, ein Beispielkommando zum Reproduzieren.

### Features vorschlagen

Ebenfalls über ein Issue, mit Begründung des Anwendungsfalls, einer Idee zur Umsetzung und möglichen Alternativen. `CHANGELOG.md` listet unter „Geplante Features (v1.1+)" bereits einige Richtungen: native PostgreSQL/MySQL-Backups, inkrementelle Backups mit rsync, eine Web-Oberfläche, Slack/E-Mail-Benachrichtigungen, Backup-Deduplizierung, Parallel-Kompression, xattr-Unterstützung.

### Code beitragen

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Ablauf laut `CONTRIBUTING.md`:
>
> ```bash
> git clone https://github.com/<dein-user>/MGD-Backup-Skill.git
> cd MGD-Backup-Skill
> git checkout -b feature/deine-feature-idee
> # Änderungen machen
> git commit -m "feat: Neue Cloud-Integration für XYZ"
> # Pull Request öffnen, Beschreibung + verlinkte Issues
> ```

### Style-Guide

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Aus `CONTRIBUTING.md`:
>
> | Element | Konvention | Beispiel |
> |---|---|---|
> | Sprache | Deutsch mit sauberen Umlauten | — |
> | Dateiname | kebab-case | `backup-install.md` |
> | Variablen | snake_case | `backup_dir`, `retention_days` |
> | Funktionen | camelCase | `backupCreate`, `restoreProject` |
> | Commits | Imperativ, Präsens | „add", „fix", „docs" |

Für Entwicklung optional empfohlen: `shellcheck` (Bash-Linter) und `yamllint` (YAML-Linter) via Homebrew.

### Sensible Daten — niemals committen

> [!WARNING]
> **⚠️ FALLSTRICK** — `CONTRIBUTING.md` und `SECURITY.md` listen übereinstimmend, was niemals in einen Commit oder Pull Request darf: `.env`-Dateien, API-Keys/Tokens/Secrets, persönliche Informationen, Datenbank-Dumps, private SSH-Keys. Diese Muster deckt `.gitignore` bereits ab — ein Blick hinein vor dem ersten Commit lohnt sich.

### Vor dem Pull Request

Checkliste aus `CONTRIBUTING.md`: lokal getestet, Tests grün (falls vorhanden), Dokumentation aktualisiert, Commits sauber (kein Debugging-Code), keine Secrets im Commit, Branch aktuell mit `main`.

Fragen dazu: [GitHub Discussions](https://github.com/MichaelGahnDESIGN/MGD-Backup-Skill/discussions) oder [Issues](https://github.com/MichaelGahnDESIGN/MGD-Backup-Skill/issues).
