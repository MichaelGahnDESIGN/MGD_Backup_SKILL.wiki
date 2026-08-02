## Fehlerbehebung

Häufige Fehler und Fragen aus `docs/wiki/06-fehlerbehandlung.md`.

### „Permission denied" beim Backup-Erstellen

Ursache: Backup-Verzeichnis existiert nicht oder fehlende Schreibrechte.

```bash
mkdir -p ~/.claude/backups/
chmod 700 ~/.claude/backups/
```

Danach `/backup-MASTER` erneut versuchen.

### „Disk space full" während des Backups

Ursache: Zielverzeichnis hat nicht genug freien Speicher.

```bash
df -h ~/.claude/backups/
```

Danach entweder alte Backups mit `/backup-delete` entfernen oder mit `/backup-MASTER --backup-dir <anderer-pfad>` auf ein anderes Verzeichnis ausweichen.

### „Corrupt backup file" beim Restore

Ursache: SHA256 der Backup-Datei stimmt nicht mit dem gespeicherten Wert überein — Datei ist beschädigt oder verändert.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Bei einem SHA256-Mismatch empfiehlt `docs/wiki/06-fehlerbehandlung.md`: das Backup mit `/backup-test` erneut prüfen, im Fehlerfall mit `/backup-delete` löschen und mit `/backup-MASTER` neu erstellen. Ein Agent sollte ein defektes Backup nicht stillschweigend zum Restore verwenden.

### „Cloud upload failed" bei AWS S3

Typischer Fehler laut Dokumentation: `InvalidAccessKeyId`. Ursache: fehlende oder falsche AWS-Zugangsdaten.

```bash
echo $AWS_ACCESS_KEY_ID
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=wJalr...
```

Danach mit `/backup-cloud --dry-run` testen, bevor der eigentliche Upload erneut läuft.

### „Encryption key not found"

Ursache: Verschlüsselung ist aktiv, aber `~/.claude/backups/.encryption-key` fehlt.

Laut `docs/wiki/06-fehlerbehandlung.md`: Schlüssel aus einer externen Sicherung zurückkopieren, falls vorhanden — sonst bleibt nur, Verschlüsselung über `/backup-install --encryption no` zu deaktivieren, wobei bereits verschlüsselte alte Backups dann nicht mehr lesbar sind.

### Selektiver Restore nicht möglich

> [!WARNING]
> **⚠️ FALLSTRICK** — In der Basis-Version lässt sich laut Dokumentation immer nur das komplette Backup wiederherstellen, keine einzelnen Dateien. Das ist nur über `/backup-GODMODE extract <backup> <pfad>` möglich — ein Befehl, der laut `skill.yaml` als `dangerous: true` markiert ist und „keine Sicherheitsgarantien" bietet.

### Debug-Modus

```bash
/backup-MASTER --verbose
/backup-MASTER --log-level debug
/backup-MASTER --dry-run
```

Logs liegen unter `~/.claude/backups/logs/` als tägliche Dateien.

### Weitere FAQ-Punkte aus der Dokumentation

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Kurzantworten aus `docs/wiki/06-fehlerbehandlung.md`:
>
> - Backup-Größen sind stark projektabhängig; ungewöhnlich große Backups lassen sich mit `/backup-test --verbose` untersuchen.
> - Kompatibilität: Linux↔Linux und macOS↔macOS vollständig kompatibel, Linux↔macOS kompatibel (außer erweiterten Dateiattributen), Windows kann laut Dokumentation Pfad-Probleme (`\` vs. `/`) verursachen.
> - Für reinen Quellcode empfiehlt die Dokumentation oft `git clone` statt Backup-Restore, da Dependencies (`npm install` u. ä.) ohnehin automatisch rekonstruiert werden.

Nicht gelöst? [GitHub Issues](https://github.com/MichaelGahnDESIGN/MGD-Backup-Skill/issues) — für Sicherheitsprobleme siehe [Sicherheit](Sicherheit.md).
