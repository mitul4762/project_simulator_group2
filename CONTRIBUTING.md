# Git workflow – Group 02

## Branches

| Branch | Purpose |
|---|---|
| `main` | Final, reviewed work. Nobody commits here directly. |
| `stage` | Checked before it goes to `main`. |
| `dev` | Integration branch. Feature branches are merged here. |
| `feature/card-<serial>-<short-title>` | One branch per Trello card, owned by the card's member. |

## Steps for every Trello card

```bash
# 1. Get the latest dev
git checkout dev
git pull origin dev

# 2. Create the branch of your card
git checkout -b feature/card-08-non-functional-requirements

# 3. Add the card text file (and any work for the card), then commit
git add cards/card-08-non-functional-requirements.txt
git commit -m "docs(card-08): add Trello card file for non-functional requirements"

# 4. Push the branch
git push -u origin feature/card-08-non-functional-requirements

# 5. Open a pull request into dev on GitHub and ask one member to review it.
#    After approval, merge it (merge commit, not squash) and move the Trello card to Done.
```

If `dev` changed while you were working, run `git pull origin dev` on your
branch, fix any conflict, commit, and push again before merging.

## Card text file

Copy `cards/card-01-setup-github-repo-trello-board.txt` and change the values.
Every file has: Card Serial, Card Title, Sprint, Assigned To, Planned, Branch,
Status, Description, Work done, Output.

## Commit messages

`<type>(card-<serial>): <what changed>`

Types: `docs`, `feat`, `fix`, `test`, `chore`. Example:
`docs(card-18): add risk table R1-R10`

## Release

When all cards of a sprint are in `dev`, `dev` is merged into `stage`, checked,
and then `stage` is merged into `main`.
