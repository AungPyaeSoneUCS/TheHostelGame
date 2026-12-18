# Co-Authoring Guide

This note documents how contributors can credit collaborators on a commit.

## Adding a co-author

Append a `Co-authored-by:` trailer to the commit message:

```text
Add a nice feature

Co-authored-by: AungPyaeSoneUIT <aungpyaesone.uit@gmail.com>
```

From the command line:

```bash
git commit -m "Add a nice feature" \
           -m "Co-authored-by: AungPyaeSoneUIT <aungpyaesone.uit@gmail.com>"
```

When committing on github.com, type `@` in the commit message field and pick the
collaborator; GitHub inserts the trailer automatically. GitHub Desktop has an
"Add co-author" option in the commit panel.

## Requirements for GitHub to credit the co-author

- The email in the trailer must be **verified and publicly visible** on the
  collaborator's GitHub account.
- Use the exact format `Co-authored-by: Name <email>` (one space after the colon).
- The commit must land in a **merged pull request**. Commits pushed directly to
  `main` do not count toward co-authoring achievements.

## Workflow for this repository

```bash
git checkout -b feature/your-change
# make your change
git add <files>
git commit -m "Add a nice feature" \
           -m "Co-authored-by: Name <email>"
git push -u origin feature/your-change
```

Then open a pull request against `main` and merge it.

## Reciprocal example

When `AungPyaeSoneUIT` authors a change and wants to credit `AungPyaeSoneUCS`
(whose email is private), use the account's GitHub-provided `noreply` address:

```text
Document reciprocal co-author example

Co-authored-by: Aung Pyae Sone <72586836+AungPyaeSoneUCS@users.noreply.github.com>
```
