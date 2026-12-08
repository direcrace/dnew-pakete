# dnew-pakete

Offizieller Paket-Index für die Dnew-Programmiersprache (`Syntax`-CLI).

- **Status:** öffentlich, kuratiert
- **Standard-Quelle der CLI:** `https://github.com/direcrace/dnew-pakete` (kann mit `--repo` / `DNEW_SYNTAX_REPO` überschrieben werden)

English version: [README.en.md](README.en.md)

## Kurzregel

Jede Person darf Pakete erstellen und einreichen. **Pakete kommen nur per Pull Request und nach manueller Prüfung/Freigabe (Approval) in den Index.** So bleiben die offiziellen Einträge nachvollziehbar und überprüft.

## So reichst du ein Paket ein (kurz)

1. Paketname prüfen: nur `a-z`, `0-9`, `_`, muss mit Kleinbuchstabe beginnen (D076), z. B. `mein_paket`.
2. Paket-Branch erstellen (Branch-Name = Paketname) mit mindestens einer gültigen `module.syn` im Branch-Root.
3. `main/index.syn` ergänzen (Eintrag unter `packages:`).
4. Pull Request öffnen. Maintainer prüfen und geben frei (oder bitten um Änderungen).

Ausführliche Anleitung: [PAKET_GUIDE.md](PAKET_GUIDE.md)

## Repository-Aufbau

- `index.syn` — Paket-Index (auf `main`). Wird von `Syntax erhalte <paket>` gelesen.
- `vorlage/module.syn` — minimale Manifest-Vorlage.
- Paket-Inhalt liegt pro Paket auf einem **Branch mit Paketnamen** (D064-Modell).

## Sicherheit / Vertrauen

- Ein Index-Eintrag bedeutet **nicht automatisch**, dass ein Paket sicher ist.
- Installation und Lockfile speichern Commit/Integrität (`module_fest.syn`) für reproduzierbare Stände (D064/D081).
- Prüfe Quellcode, Lizenz und Abhängigkeiten vor der Nutzung.