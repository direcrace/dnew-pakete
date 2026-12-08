# Package Guide (English)

This guide explains how to submit a package to the Dnew package index.

Deutsche Version: [PAKET_GUIDE.md](PAKET_GUIDE.md)

## Principle

- Anyone can build packages.
- **Only reviewed pull requests** are merged into the official index (manual approval).
- The index is curated so names, metadata, and package sources stay traceable.

## 1. Package name

The name must follow Dnew rules (D076):

- only lowercase letters `a-z`, digits `0-9`, underscore `_`
- must start with a lowercase letter
- regex: `[a-z][a-z0-9_]*`

Examples: `math_extra`, `json_tools`  
Not allowed: `MyPackage`, `1test`, `json-tools`

## 2. `module.syn` (manifest)

Every package needs a valid `module.syn` in the root of the package branch. Minimal template: [`vorlage/module.syn`](vorlage/module.syn).

Important fields (D080–D083):

- `format: 1`
- `name: "my_package"`
- `version: 1.0.0` (SemVer `MAJOR.MINOR.PATCH`)
- `required-dnew: 0.1.0`
- `git: https://github.com/<owner>/<repo>` (`https://` only)
- `dependencies: {}` or `name: "^1.0.0"` (version/constraint as text)

Format note (`.syn`): UTF-8, LF, 4-space indentation (or consistent tabs), `//` comments only at line start/after whitespace. The canonical writer sorts keys alphabetically.

## 3. Create the package branch

D064 model: the branch name is the package name.

```bash
git checkout --orphan my_package
# add package files + module.syn
git add .
git commit -m "my_package 0.1.0"
git push -u origin my_package
```

The package may live in the same repo or a separate repo. The index entry must point to the correct `git` source.

## 4. Add an index entry in `main/index.syn`

`index.syn` on `main` uses this format:

```syn
format: 1
packages:
    my_package:
        git: "https://github.com/<owner>/<repo>"
        ref: "my_package"
        description: "Short description"
```

- `git`: repository URL (`https://`)
- `ref`: branch/ref (usually the package name in D064)

## 5. Open a pull request

The PR should include:

- change to `index.syn` (new entry)
- link to package branch/repo
- short description, license, minimal usage info
- dependency notes (if any)

## 6. Review / approval (maintainers)

Before merge, maintainers typically check:

- package name is valid and not abusive
- `module.syn` exists and is valid
- `git`/`ref` is reachable
- no obvious malicious content
- license/source is clear

After approval, the PR is merged; then the package can be found via `Syntax erhalte <name>`.

## For users

```powershell
Syntax init --name my_project --git https://github.com/<owner>/<repo>
Syntax erhalte my_package
Syntax pruefe
```

Optional local/other source:

```powershell
Syntax erhalte my_package --repo https://github.com/direcrace/dnew-pakete
```