## Cloud-Integration

`/backup-cloud` richtet Off-Site-Backups ein. Inhalt zusammengetragen aus `docs/wiki/02-befehlsreferenz.md`, `docs/wiki/03-konfiguration.md`, `docs/wiki/05-sicherheit.md` und `skill.yaml` (`integrations:`).

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Für Cloud-Backups nennt die README als Voraussetzung `curl` oder `aws-cli` (optional, nur für Cloud-Backups). Ohne eines der beiden Tools kann `/backup-cloud` laut Dokumentation nicht hochladen.

### Unterstützte Provider

`docs/wiki/02-befehlsreferenz.md` listet im interaktiven Menü von `/backup-cloud` sechs Provider:

| Provider | In `skill.yaml` unter `integrations:` gelistet? |
|---|---|
| AWS S3 | Ja (`aws-s3`) |
| Azure Blob Storage | Ja (`azure-blob`) |
| Google Cloud Storage | Ja (`gcp-storage`) |
| Wasabi (S3-kompatibel) | Nein |
| DigitalOcean Spaces | Nein |
| Minio (Self-Hosted) | Nein |

> [!WARNING]
> **⚠️ FALLSTRICK** — Wasabi, DigitalOcean Spaces und Minio tauchen im interaktiven Menü von `/backup-cloud` (`docs/wiki/02-befehlsreferenz.md`) auf, sind aber in `skill.yaml` unter `integrations:` nicht als eigene Integration deklariert — dort stehen nur `aws-s3`, `azure-blob` und `gcp-storage`. Für die drei zusätzlichen Provider gibt es im Repository keine gesonderte Konfigurationsdoku.

### Ablauf laut `/backup-cloud`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Schrittfolge aus `docs/wiki/02-befehlsreferenz.md`, am Beispiel AWS S3:
>
> ```
> /backup-cloud
> → Provider wählen (z. B. AWS S3)
> → AWS_ACCESS_KEY eingeben (wird nicht gespeichert)
> → AWS_SECRET_KEY eingeben (wird nicht gespeichert)
> → S3_BUCKET angeben
> → S3_REGION angeben
> → Encryption (AES-256) ja/nein
> → Test-Upload
> ```
>
> Zugangsdaten werden laut Dokumentation ausschließlich für den laufenden Vorgang abgefragt, nicht persistiert — für automatisierte/geplante Cloud-Backups müssen sie stattdessen als Umgebungsvariablen gesetzt sein (siehe [Konfiguration](Konfiguration.md)).

### Konfiguration je Provider

Aus `docs/wiki/03-konfiguration.md`:

```yaml
cloud:
  provider: aws
  enabled: true
  aws:
    bucket: my-company-backups
    region: eu-central-1
    # Credentials aus Umgebungsvariablen:
    # export AWS_ACCESS_KEY_ID=...
    # export AWS_SECRET_ACCESS_KEY=...
```

```yaml
cloud:
  provider: azure
  enabled: true
  azure:
    container: my-backups
    storage_account: mystorageaccount
    # Credentials aus Umgebungsvariablen:
    # export AZURE_STORAGE_CONNECTION_STRING=...
```

```yaml
cloud:
  provider: gcp
  enabled: true
  gcp:
    bucket: my-company-backups
    project_id: my-gcp-project
    # Credentials aus Umgebungsvariablen:
    # export GOOGLE_APPLICATION_CREDENTIALS=/path/to/key.json
```

### Sicherheit bei Cloud-Backups

Aus `docs/wiki/05-sicherheit.md` — empfohlene IAM-Policy mit minimalem Zugriff für AWS S3:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::my-backups/*"
    }
  ]
}
```

Weitere Empfehlungen aus derselben Quelle:

- AWS-Zugangsschlüssel monatlich rotieren (alte Keys im AWS-Konsole erst nach Umstellung löschen)
- Backup-Region an Datenschutz-Anforderungen ausrichten (z. B. `eu-central-1`/Frankfurt für DSGVO-Vorgaben)
- Cloud-Backups mit personenbezogenen Daten verschlüsseln, siehe [Sicherheit](Sicherheit.md)

Weiter zu [Sicherheit](Sicherheit.md) oder zurück zur [Befehlsreferenz](Befehlsreferenz.md).
