---
name: commit
description: "Create git commits that strictly follow Conventional Commits 1.0.0, always using `git commit -s` (Signed-off-by). Before committing, guard the branch: if the current branch is not a feature branch, ask the user for a branch name and create it from main/master. After committing, push the feature branch to origin."
---

# Commit

Use this skill whenever asked to stage, commit, amend, or write a commit message.

The words MUST, MUST NOT, REQUIRED, SHALL, SHOULD, SHOULD NOT, RECOMMENDED, MAY, and OPTIONAL are interpreted as described in RFC 2119.

## Non-negotiable rules

1. **Branch guard first.** Never commit on `main`, `master`, or another non-feature branch. If the current branch is not a feature branch, stop and ask the user for a branch name, then create it from `main`/`master`. See [Branch guard](#branch-guard).
2. **Always use `-s`.** Every commit this skill creates MUST run as `git commit -s` (or `git commit -s -F -` / `git commit -s --amend`), which adds the `Signed-off-by` trailer. Never commit without it.
3. **Message MUST be Conventional Commits 1.0.0.** Follow the format and the normative rules below exactly.
4. **Never bypass hooks.** Do not use `--no-verify`, `--no-gpg-sign`, or any equivalent unless the user explicitly asks. If a hook fails, fix the cause.
5. **Push to origin after commit.** Every successful commit MUST be followed by a push of the current feature branch to `origin` (see [Pushing](#pushing)). Never force-push, and never tag or amend published history unless the user explicitly asks.

## Branch guard

A **feature branch** is any working branch that is not a protected/integration branch. Protected branches are `main`, `master`, `develop`, `dev`, `staging`, `production`, `release/*`, and `hotfix/*`. Detached HEAD is also not a feature branch.

Before staging or committing:

```sh
current="$(git branch --show-current)"
printf '%s\n' "$current"
```

If the branch is empty (detached HEAD) or is a protected branch:

1. **Do not stage or commit.** Stop.
2. Ask the user for a branch name, for example:
   > Current branch is `main`, which is not a feature branch. What branch name should I create from `main`?
   Offer sensible suggestions based on the change, for example `feat/add-inventory-export` or `fix/pricing-rounding`.
3. Wait for the user's answer. Do not invent and use a branch name without confirmation.
4. Create the branch from `main`/`master`:

```sh
# Prefer main; fall back to master. Stop and ask if neither exists.
base=main
git rev-parse --verify --quiet refs/heads/main >/dev/null || base=master
git rev-parse --verify --quiet "refs/heads/$base" >/dev/null || { echo "No main/master branch"; exit 1; }

git fetch origin --prune
git checkout "$base"
git pull --ff-only
git checkout -b "<user-provided-branch>"
```

5. Validate the name before creating it: `git check-ref-format --branch "<name>"`.
6. Never overwrite or reset an existing branch. If the name already exists, ask for another.
7. Never stash, discard, or overwrite the user's uncommitted work to switch branches. If the working tree prevents checkout, stop and ask.

If the current branch is a feature branch, commit on it. If it is unclear whether the branch counts as a feature branch, ask.

## Staging

1. Inspect before staging:

```sh
git status --short
git diff
git diff --staged
```

2. Stage only files that belong to the requested change, using explicit paths:

```sh
git add path/to/file another/path
```

3. Avoid `git add -A` / `git add .` unless every change belongs to one logical commit or the user explicitly asks.
4. Never stage secrets, credentials, build output, or unrelated user changes.
5. If the changes span more than one logical change or commit type, create multiple commits instead of one mixed commit.
6. Review `git diff --staged` once more before committing.

## Message format

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

### Header

- **type** — REQUIRED. A lowercase noun such as `feat`, `fix`, `docs`. Followed by the OPTIONAL scope, OPTIONAL `!`, then a REQUIRED colon and a single space.
- **scope** — OPTIONAL. A noun in parentheses describing the affected section, e.g. `feat(parser):`. Lowercase, no spaces; hyphen/underscore/dot allowed.
- **`!`** — only when the commit introduces a breaking change. Placed immediately before the `:`.
- **description** — REQUIRED. A short summary immediately after `: `. Use imperative mood, lowercase first letter, no trailing period. Keep the header concise, ideally within 72 characters.

Allowed types (use lowercase, consistently):

| Type       | Use for                                   | SemVer effect |
| ---------- | ----------------------------------------- | ------------- |
| `feat`     | A new feature                             | MINOR         |
| `fix`      | A bug fix                                 | PATCH         |
| `docs`     | Documentation only                        | none          |
| `style`    | Formatting/whitespace, no code semantics  | none          |
| `refactor` | Code change that is neither feat nor fix  | none          |
| `perf`     | Performance improvement                   | none          |
| `test`     | Adding or fixing tests                    | none          |
| `build`    | Build system or dependencies              | none          |
| `ci`       | CI configuration                          | none          |
| `chore`    | Maintenance work                          | none          |
| `revert`   | Reverting a previous commit               | none          |

Other noun types MAY be used, but they have no implicit SemVer effect and MUST still fit the format. `feat` MUST be used for new features; `fix` MUST be used for bug fixes.

### Body

- OPTIONAL. MUST begin one blank line after the description.
- Free-form; MAY contain any number of newline-separated paragraphs.
- Explain **what** changed and **why**, not a line-by-line how. Wrap around 72 characters.

### Footers

- OPTIONAL. MUST begin one blank line after the body (or after the description when there is no body).
- Each footer MUST be a word token, then `: ` or `<space>#`, then a value, e.g. `Reviewed-by: Z`, `Refs: #123`.
- A token MUST use `-` instead of whitespace, e.g. `Acked-by`. The one exception is `BREAKING CHANGE`.
- A footer value MAY contain spaces and newlines. Parsing ends at the next valid token/separator pair.
- `Signed-off-by` is added automatically by `-s`. Never add a duplicate manually. If it is already present, do not add another.
- Do not put footers on the same line as the description; they must be separated by a blank line from the body/description.

### Breaking changes

A breaking change MUST be indicated either:

- with `!` immediately before the `:` in the header, e.g. `feat(api)!: remove legacy endpoint`, and/or
- with a footer whose token is the uppercase text `BREAKING CHANGE`, followed by `: ` and a description:
  `BREAKING CHANGE: the v1 endpoint has been removed`

If `!` is used, the `BREAKING CHANGE:` footer MAY be omitted. `BREAKING-CHANGE` is synonymous with `BREAKING CHANGE` as a footer token. Breaking changes MAY be part of a commit of any type.

## Committing

Always include `-s`. Prefer a heredoc so blank lines and footers are exact:

```sh
git commit -s -F - <<'EOF'
feat(parser): add ability to parse arrays

Support array literals and nested arrays in the parser.

BREAKING CHANGE: bare identifiers are now parsed as variables
Refs: #123
EOF
```

Single-line commits:

```sh
git commit -s -m "fix(pricing): prevent rounding drift on totals"
```

Rules:

- `git commit -s` is REQUIRED. The `Signed-off-by` trailer is appended automatically. Here `-s` means `--signoff`; it is not `-S`/`--gpg-sign` (GPG signing is controlled separately by `commit.gpgsign`).
- Do not add `Signed-off-by` yourself; do not duplicate it.
- Do not use `--no-verify`.
- Do not amend unless the user explicitly asks. If amending, use `git commit -s --amend` and verify that exactly one `Signed-off-by` line remains.
- Do not use `--allow-empty` unless explicitly asked.

## Pushing

After a successful commit, push the current feature branch to `origin`.

1. Confirm the remote exists:

```sh
git remote get-url origin
```

If `origin` is missing, stop and ask the user. Do not invent or add a remote.

2. Push the branch, setting upstream on the first push:

```sh
branch="$(git branch --show-current)"
if git rev-parse --verify --quiet "@{upstream}" >/dev/null; then
  git push
else
  git push -u origin "$branch"
fi
```

3. Rules:
   - Push only the current feature branch. Never `git push --all` or `git push --tags`.
   - Never force-push (`--force` / `--force-with-lease`) unless the user explicitly asks.
   - If the push is rejected (e.g. non-fast-forward), do not force. Stop, explain, and ask the user how to proceed — typically by integrating remote changes first.
   - If authentication fails, stop and ask the user; do not retry with credentials embedded in commands.

## Verify before finishing

```sh
git status -sb
git status --short
git log -1 --format=%B
git show --stat --oneline HEAD
```

Checklist:

- [ ] Current branch is a feature branch; if not, the user chose the branch name and it was created from `main`/`master`.
- [ ] Header matches `^[a-z][a-z0-9-]*(\([a-z0-9][a-z0-9._-]*\))?!?: .+$`.
- [ ] Exactly one colon+space after the type/scope/`!`; description is imperative and has no trailing period.
- [ ] Any breaking change is marked with `!` and/or an uppercase `BREAKING CHANGE:` footer.
- [ ] Body and footers are separated by blank lines.
- [ ] Footer tokens use `-` instead of spaces (except `BREAKING CHANGE`).
- [ ] `Signed-off-by:` is present exactly once, added by `-s`.
- [ ] No secrets, generated files, or unrelated changes are included.
- [ ] The current feature branch was pushed to `origin`; upstream is set and no unpushed commits remain (`git status -sb` shows it is up to date with `origin/<branch>`).

## Examples

```text
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

```text
feat(api)!: send an email to the customer when a product is shipped
```

```text
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Reviewed-by: Z
Refs: #123
```

```text
docs: correct spelling of CHANGELOG
```

```text
feat(lang): add Polish language
```

Incorrect, do not produce:

```text
Feat: Add new thing.            # capitalized type, trailing period
feature: add new thing          # invented type outside the format
feat add new thing              # missing colon and space
feat: add new thing

BREAKING CHANGE: ...            # missing blank line before footer
```
