# Paket-Guide (Deutsch)

Diese Anleitung erklärt, wie du ein Paket für den Dnew-Paketindex einreichst.

English version: [PAKET_GUIDE.en.md](PAKET_GUIDE.en.md)

## Grundprinzip

- Jeder darf Pakete bauen.
- **Nur geprüfte Pull Requests** werden in den offiziellen Index übernommen (manuelles Approval).
- Der Index ist kuratiert, damit Namen, Metadaten und Paketquellen nachvollziehbar bleiben.

## 1. Paketname

Der Name muss dem Dnew-Format entsprechen (D076):

- nur Kleinbuchstaben `a-z`, Ziffern `0-9`, Unterstrich `_`
- muss mit einem Kleinbuchstaben beginnen
- Regex: `[a-z][a-z0-9_]*`

Beispiele: `mathe_extra`, `json_tools`  
Nicht erlaubt: `MeinPaket`, `1test`, `json-tools`

## 2. `module.syn` (Manifest)

Jedes Paket braucht eine gültige `module.syn` im Root des Paket-Branches. Minimalvorlage: [`vorlage/module.syn`](vorlage/module.syn).

Wichtige Felder (D080–D083):

- `format: 1`
- `name: "mein_paket"`
- `version: 1.0.0` (SemVer `MAJOR.MINOR.PATCH`)
- `required-dnew: 0.1.0`
- `git: https://github.com/<owner>/<repo>` (nur `https://`)
- `dependencies: {}` oder `name: "^1.0.0"` (Version/Constraint als Text)

Hinweis zum Format (`.syn`): UTF-8, LF, 4 Leerzeichen Einrückung (oder konsistent Tabs), `//` nur als Kommentar am Zeilenanfang/nach Whitespace. Der kanonische Writer schreibt Schlüssel alphabetisch.

## 3. Paket-Branch anlegen

D064-Modell: Der Branchname entspricht dem Paketnamen.

```bash
git checkout --orphan mein_paket
# Paketdateien + module.syn hinzufügen
git add .
git commit -m "mein_paket 0.1.0"
git push -u origin mein_paket
```

Das Paket kann im gleichen Repo oder in einem eigenen Repo liegen. Der Index-Eintrag muss auf die richtige `git`-Quelle zeigen.

## 4. Index-Eintrag in `main/index.syn`

`index.syn` auf `main` hat dieses Format:

```syn
format: 1
packages:
    mein_paket:
        git: "https://github.com/<owner>/<repo>"
        ref: "mein_paket"
        description: "Kurze Beschreibung"
```

- `git`: Repository-URL (`https://`)
- `ref`: Branch/Ref (bei D064 üblicherweise der Paketname)

## 5. Pull Request öffnen

PR sollte enthalten:

- Änderung an `index.syn` (neuer Eintrag)
- Link zum Paket-Branch/Repo
- kurze Beschreibung, Lizenz, minimale Nutzungsinfo
- Hinweis auf Abhängigkeiten (falls vorhanden)

## 6. Review / Approval (Maintainer)

Vor dem Merge prüfen Maintainer typischerweise:

- Paketname gültig und nicht missbräuchlich
- `module.syn` vorhanden und gültig
- `git`/`ref` erreichbar
- keine offensichtlichen Schad-/Malware-Inhalte
- Lizenz/Quelle nachvollziehbar

Nach Approval wird der PR gemergt; danach ist das Paket über `Syntax erhalte <name>` auffindbar.

## Für Nutzer

```powershell
Syntax init --name mein_projekt --git https://github.com/<owner>/<repo>
Syntax erhalte mein_paket
Syntax pruefe
```

Optional lokale/andere Quelle:

```powershell
Syntax erhalte mein_paket --repo https://github.com/direcrace/dnew-pakete
```