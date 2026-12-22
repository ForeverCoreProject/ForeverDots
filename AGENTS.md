# AGENTS.md — ForeverDots

Our copy of the ForeverDots addon (`ForeverDots`), forked from Karrz's bot tree (Karrz1/ForeverCore `forever-bots`,
`src/modules/PlayerbotV2/Addon`) and packaged for the TrinityForeverCore launcher. The cross-tree agreements in
`~/Developer/github.com/blairham/AGENTS.md` apply; this file adds what is specific to this repository.

## Quick reference

| Target | Does |
|---|---|
| `make package` | `dist/ForeverDots-<version>.zip` from the addon folders |
| `make check` | package, then `tools/check.sh`: what the launcher's website will accept |
| `make sync REF=<ref>` | merge upstream's changes since `REF` in `UPSTREAM` (three-way), then bump `REF` |
| `make clean` | remove `dist/` and `build/` |

## Rules

- **The addon folders are the source of truth and ours to edit.** Keep the original authors' credits in each TOC and
  README, and note our changes in the addon's own changelog if it has one.
- **Upstream changes come in by `make sync`, never by copying folders over.** `tools/sync.sh` applies upstream's diff
  with `git apply --3way`, so our edits survive and overlapping edits stop as conflict markers. Commit the sync (with
  the `UPSTREAM` bump) as its own commit, separate from our edits.
- Don't reformat upstream's files (whitespace, line endings, renames): every byte changed needlessly is a future sync
  conflict. That is why the whitespace hooks and misspell skip the addon folders.
- A fix worth having upstream can still go to Karrz1/ForeverCore, but only with Blair's go-ahead, since it goes out
  under his name.
- Every TOC must keep `## Interface:` listing 16001; `make check` fails otherwise.

## CI and release

- `.github/workflows/ci.yml` runs `make check` on every push and PR.
- **Releasing is release-please's.** Every push to `main` updates one standing pull request, `chore(main): release
  X.Y.Z`, with the bump and the CHANGELOG.md section worked out from the Conventional Commit subjects since the last
  release. **Merging it is the release, and only the maintainer merges it**: release-please tags `vX.Y.Z`, creates the
  GitHub release, and calls `release.yml`, which runs `make check` at the tag's version, adds the build's provenance
  (`UPSTREAM`) to the notes and attaches `ForeverDots-<version>.zip` and a `release.json` marking it as the WoW
  Forever (interface 16001) build. The launcher's Addons tab finds it because the website lists
  `ForeverCoreProject/ForeverDots` in its `sources.json` and reads the latest release. A hand-pushed tag releases
  nothing.
- **PR titles are Conventional Commits** (`pr-title.yml` checks them): `feat(scope): …` is a minor bump while below
  1.0, `fix: …` a patch, `feat!: …` breaking; `docs`/`ci`/`build`/`refactor`/`test`/`chore`/`style` are left out of the
  changelog. The squash commit takes the PR title. A commit that reached `main` with another subject can be named for
  release-please by a `BEGIN_COMMIT_OVERRIDE` … `END_COMMIT_OVERRIDE` block in its merged PR's body (messages
  separated by a blank line; never write the opening marker anywhere else in a body).
- Release-please runs as the organization's release GitHub App: `RELEASE_APP_CLIENT_ID` (variable) and
  `RELEASE_APP_PRIVATE_KEY` (secret), both organization-wide, so its pull request triggers the checks.
