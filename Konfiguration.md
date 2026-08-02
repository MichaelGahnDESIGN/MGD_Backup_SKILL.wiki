## Konfiguration

`skill.yaml` definiert das Konfigurationsschema (`config_schema:`), `docs/wiki/03-konfiguration.md` zeigt die praktische YAML-Struktur nach der Installation.

### Konfigurationsschema aus `skill.yaml`

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Diese sechs Schlüssel sind in `skill.yaml` unter `config_schema:` formal deklariert (Typ, Default, Beschreibung).

| Schlüssel | Typ | Default | Beschreibung |
|---|---|---|---|
| `backup_dir` | string | `~/.claude/backups` | Speicherort für Backups |
| `retention_days` | integer | `30` | Backups älter als N Tage löschen (0 = manuell) |
| `encryption` | boolean | `false` | AES-256 für alle Backups aktivieren |
| `compression` | string (enum) | `bzip2` | `gzip`, `bzip2` oder `xz` |
| `cloud_provider` | string | — | Primärer Cloud-Provider (`aws`, `azure`, `gcp`, `none`) |
| `log_level` | string (enum) | `info` | `debug`, `info`, `warn`, `error` |

### Beispiel-Konfiguration nach der Installation

`docs/wiki/03-konfiguration.md` zeigt, wie die Konfiguration nach `/backup-install` typischerweise aussieht:

```yaml
backup:
  backup_dir: ~/.claude/backups/
  retention_days: 30
  compression: bzip2
  log_level: info

cloud:
  provider: aws
  enabled: false
  aws:
    bucket: my-backups
    region: eu-central-1
    # ACCESS_KEY_ID und SECRET_ACCESS_KEY aus ENV laden!

encryption:
  enabled: false
  algorithm: aes-256
  # ENCRYPTION_KEY aus ENV laden!

schedule:
  enabled: false
  daily_at: "23:00"
  weekly_day: sunday
  weekly_at: "02:00"
```

Details zu `cloud:` stehen in [Cloud-Integration](Cloud-Integration.md).

### Einzelne Einstellungen

**`retention_days`** — steuert, wie lange Backups automatisch aufbewahrt werden, z. B. `7` für tägliche Rotation oder `365` für Archive.

**`compression`** — Abwägung zwischen Geschwindigkeit und Größe: `gzip` (schnell, mittlere Kompression), `bzip2` (Standard, langsamer, bessere Kompression), `xz` (am langsamsten, beste Kompression).

**Logging** — Logs landen unter `~/.claude/backups/logs/` als tägliche Dateien (z. B. `2026-06-20.log`).

### Secrets gehören niemals in die Konfiguration

> [!WARNING]
> **⚠️ FALLSTRICK** — `docs/wiki/03-konfiguration.md` zeigt explizit ein Negativbeispiel: Cloud-Zugangsdaten dürfen nicht direkt in die YAML-Konfiguration geschrieben werden.
>
> ```yaml
> # NICHT TUN!
> aws:
>   access_key: AKIA...
>   secret_key: wJalrXU...
> ```
>
> Stattdessen gehören Zugangsdaten in Umgebungsvariablen, z. B. in `.bashrc`/`.zshrc` (lokal, nicht in Git):
>
> ```bash
> export AWS_ACCESS_KEY_ID=AKIA...
> export AWS_SECRET_ACCESS_KEY=wJalrXU...
> ```

### Overrides pro Befehl

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Einzelne Befehle können die Standardkonfiguration laut `docs/wiki/03-konfiguration.md` gezielt überschreiben, ohne die globale Konfiguration zu ändern:
>
> ```bash
> /backup-cloud --provider aws --bucket special-backups
> /backup-MASTER --compression xz
> /backup-MASTER --retention 90
> ```

Weiter zu [Cloud-Integration](Cloud-Integration.md) oder [Sicherheit](Sicherheit.md).
