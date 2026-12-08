# dnew-pakete

Official package index for the Dnew programming language (`Syntax` CLI).

- **Status:** public, curated
- **CLI default source:** `https://github.com/direcrace/dnew-pakete` (can be overridden with `--repo` / `DNEW_SYNTAX_REPO`)

Deutsche Version: [README.md](README.md)

## Short rule

Anyone can create and submit packages. **Packages are added only via pull request and after manual review/approval.** This keeps official index entries traceable and reviewed.

## How to submit a package (short)

1. Check package name: only `a-z`, `0-9`, `_`, must start with a lowercase letter (D076), e.g. `my_package`.
2. Create a package branch (branch name = package name) with a valid `module.syn` in the branch root.
3. Add an entry to `main/index.syn` (under `packages:`).
4. Open a pull request. Maintainers review and approve (or request changes).

Detailed guide: [PAKET_GUIDE.en.md](PAKET_GUIDE.en.md)

## Repository layout

- `index.syn` — package index (on `main`). Read by `Syntax erhalte <package>`.
- `vorlage/module.syn` — minimal manifest template.
- Package content lives on a **branch named after the package** (D064 model).

## Safety / trust

- An index entry does **not** automatically mean a package is safe.
- Install/lockfile records commit/integrity (`module_fest.syn`) for reproducible states (D064/D081).
- Review source code, license, and dependencies before use.