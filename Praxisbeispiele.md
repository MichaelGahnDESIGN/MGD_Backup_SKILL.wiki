## Praxisbeispiele

Zusammengefasst aus den sechs Dateien in `examples/`. Jedes Beispiel zeigt, welche Verzeichnisse pro Projekttyp typischerweise ausgeschlossen werden und wie Restore abläuft.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Das Grundmuster ist bei allen Projekttypen gleich: einmalig `/backup-install`, danach `/backup-MASTER` → „Einzelnes Projekt" (oder „Mehrere Projekte" bei Multi-Repo-Setups) → Zielverzeichnis angeben. Projektspezifisch ist nur, welche Verzeichnisse als „rekonstruierbar" gelten und deshalb typischerweise ausgeschlossen werden.

### Flutter-App (`examples/flutter-app-backup.md`)

Ausgeschlossen: `.git/` (Git übernimmt die Historie), `.dart_tool/` (entsteht neu durch `flutter pub get`), `build/` (entsteht neu durch `flutter build`), Secrets (`.env`, `*.key`), `PlayTest/`, `*.sql`/`*.dump`.

Beispielrechnung aus der Datei: ein 5,2-GB-Projekt wird nach Filterung auf ca. 420 MB reduziert, komprimiert (bzip2) auf ca. 48 MB.

Restore laut Beispiel: SHA256 prüfen → entpacken → Git klonen (letzter Commit) → `flutter pub get` ausführen. Das Projekt soll danach ohne weitere manuelle Schritte einsatzbereit sein.

### Node.js/Express-App (`examples/nodejs-app-backup.md`)

Ausgeschlossen: `node_modules/` (aus `package.json` rekonstruierbar), `.env`, `.git/`, `dist/`/`build/`, Logs.

Beispielrechnung: 350 MB mit `node_modules` → 3,2 MB nach Filterung → 2,1 MB komprimiert.

Restore: entpacken → `npm install` (laut Beispiel ca. 1 Minute) → `.env` ggf. separat aus dem Secrets-Speicher einspielen.

### Python/Django-Projekt (`examples/python-django-backup.md`)

Zwei-Schritt-Strategie: Quellcode über `/backup-MASTER` sichern (ausgeschlossen: `venv/`/`.venv/`, `__pycache__/`, `*.pyc`, `.env`), Datenbank **separat und manuell** über `python manage.py dumpdata` oder `pg_dump`.

Beispielrechnung: Code ohne `venv` 8,5 MB (komprimiert 2,1 MB), Datenbank als JSON 450 MB (komprimiert ca. 45 MB).

Restore: Code über `/backup-restore`, danach manuell `python -m venv venv`, `pip install -r requirements.txt`, `python manage.py loaddata` bzw. `psql < db_backup.sql`.

### Website/Laravel auf Live-Server (`examples/website-backup.md`)

Quellcode lokal über `/backup-MASTER` sichern, Datenbank-Dump manuell per SSH vom Live-Server holen (`mysqldump` + `scp`), danach optional über `/backup-cloud` zu AWS S3 hochladen.

> [!WARNING]
> **⚠️ FALLSTRICK** — Die Datei nennt für das Entfernen von Secrets aus einem SQL-Dump den Befehl `/backup-godmode filter-secrets <datei>` — klein geschrieben. `skill.yaml` definiert den Befehl dagegen als `backup-GODMODE` (großgeschrieben), wie auch `/backup-Snapshot`, `/backup-Assistent` und `/backup-MASTER` groß geschrieben werden. Diese Schreibweise ist im Repository nicht einheitlich.

### Docker-Container (`examples/docker-backup.md`)

`/backup-MASTER` erkennt laut Beispiel automatisch `docker-compose.yml`/`Dockerfile`e und sichert diese inklusive `.env`-Dateien (durch den Secrets-Filter geschützt) und lokaler Volumes. Laufende Container-Daten selbst werden **nicht** automatisch gesichert — dafür muss der Container manuell pausiert und ein Dump gezogen werden (`docker-compose pause`, `pg_dump`, `docker-compose unpause`).

Restore: `docker-compose.yml` wiederherstellen, Images pullen, `docker-compose up`, Datenbank-Dump einspielen.

### Mehrere Projekte gleichzeitig (`examples/multi-project-backup.md`)

`/backup-MASTER` → „Mehrere Projekte" sichert mehrere Pfade nacheinander, jeweils als eigenes Archiv, mit einem gemeinsamen Manifest (`backup_manifest_<datum>.json`). Einzelne Projekte lassen sich über `/backup-restore` unabhängig voneinander wiederherstellen. Genannte Anwendungsfälle: tägliches Sichern aller Projekte, Backup vor einem Release, Team-weites Repo-Archiv, Server-Migration.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Welche Verzeichnisse als „rekonstruierbar" gelten (`node_modules/`, `.dart_tool/`, `venv/`, `build/` …), steht nur in den einzelnen `examples/`-Dateien. `skill.yaml` selbst listet unter `security.secret_filtering` ausschließlich Secrets-Muster (`.env`, `*.key`, `*.pem`, `*.sql`, `PlayTest*`), keine Build-/Dependency-Caches. Für neue Projekttypen ohne passendes Beispiel ist unklar, welche Verzeichnisse automatisch ausgeschlossen würden.

Zurück zur [Befehlsreferenz](Befehlsreferenz.md) oder weiter zur [Fehlerbehebung](Fehlerbehebung.md).
