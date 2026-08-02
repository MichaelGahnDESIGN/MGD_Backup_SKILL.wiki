## Sicherheit

Zusammengestellt aus `SECURITY.md`, `docs/wiki/05-sicherheit.md`, `skill.yaml` (`security:`) und `.gitignore`.

### Automatische Secrets-Filterung

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Diese Muster sind laut `skill.yaml` (`security.secret_filtering`) und `.gitignore` immer von Backups ausgeschlossen — unabhängig von Projekt-spezifischen Filtern.

| Muster | Grund (laut `skill.yaml`) |
|---|---|
| `*.env*`, `.env*` | Environment-Variablen (Tokens, API-Keys) |
| `*.key` | Private Keys |
| `*.pem` | Zertifikate |
| `*.sql` | Datenbank-Dumps mit Produktivdaten |
| `PlayTest*` | Test-Artefakte (lokal-only) |

`.gitignore` ergänzt zusätzlich `id_rsa*`, `*.sql.gz`, `*.dump`, `credentials.*`, `secrets.*` und `.aws/credentials`.

### SHA256-Integrität

Jedes Backup erhält laut `docs/wiki/05-sicherheit.md` einen SHA256-Hash, der bei `/backup-test` und `/backup-restore` erneut geprüft wird. Das soll beschädigte Dateien, Manipulation und unvollständige Cloud-Übertragungen erkennbar machen.

### Verschlüsselung ist optional, nicht Standard

> [!WARNING]
> **⚠️ FALLSTRICK** — In `skill.yaml` steht unter `config_schema.encryption`: Typ `boolean`, Default `false`. Ein frisch installiertes System (`/backup-install` mit Standardwerten) erzeugt also **unverschlüsselte** Backups, auch wenn README und `SECURITY.md` Sicherheit als „höchste Priorität" bewerben. Verschlüsselung muss aktiv über `/backup-install` (Frage „Verschlüsselung aktivieren?") oder in der Konfiguration eingeschaltet werden.

Wird Verschlüsselung aktiviert, speichert das System den Schlüssel laut `docs/wiki/05-sicherheit.md` unter `~/.claude/backups/.encryption-key`; verschlüsselte Archive erhalten die Endung `.tar.bz2.enc` statt `.tar.bz2`.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Weise Nutzer beim Aktivieren der Verschlüsselung ausdrücklich darauf hin, den Schlüssel extern zu sichern (z. B. Passwort-Manager). `docs/wiki/05-sicherheit.md` formuliert es so: „Wenn Schlüssel verloren → Backups sind NICHT wiederherstellbar!" Ein Agent sollte diesen Hinweis nicht überspringen.

### Audit-Logging

Alle Backup-Aktionen werden protokolliert unter `~/.claude/backups/logs/` (bzw. `~/.claude/backup/logs/` laut `SECURITY.md`). Die Logs sollen laut Dokumentation keine Secrets enthalten, da diese vorher gefiltert werden.

### Datenschutz (DSGVO/CCPA)

`docs/wiki/05-sicherheit.md` nennt für Backups mit personenbezogenen Daten: Recht auf Löschung über `/backup-delete`, Verschlüsselung aktivieren, sowie den Speicherort an Datenschutz-Anforderungen ausrichten (z. B. `eu-central-1`/Frankfurt statt Regionen mit schwächerem Datenschutzrecht). Details zur Cloud-Konfiguration stehen in [Cloud-Integration](Cloud-Integration.md).

### Sicherheitsproblem melden

> [!WARNING]
> **⚠️ FALLSTRICK** — `docs/wiki/05-sicherheit.md` und `docs/wiki/06-fehlerbehandlung.md` nennen als Meldeadresse für Sicherheitsprobleme die Platzhalteradresse `security@example.com`. Das ist erkennbar eine unausgefüllte Vorlage. Die verbindliche Adresse steht in `SECURITY.md` (Projekt-Root): private E-Mail an [michaelgahndesign@gmail.com](mailto:michaelgahndesign@gmail.com). Sicherheitsprobleme **nicht** als öffentliches GitHub-Issue melden.

Meldung sollte laut `SECURITY.md` enthalten: Problembeschreibung, Reproduktionsszenario, Auswirkung.

Weiter zu [Fehlerbehebung](Fehlerbehebung.md) oder zurück zur [Konfiguration](Konfiguration.md).
