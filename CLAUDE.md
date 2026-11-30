# CLAUDE.md

## Working discipline

Substantive changes follow `thegraph`. Before designing one, or writing against
`just_tooltip` / `flutter_ime`, read its build
[`docs/agents/thegraph.md`](docs/agents/thegraph.md).

- Commit to `main` directly; stage the touched paths by name, never `git add -A`.
  End the message with `Fixes #n`. Push only when asked.
- Before a release, run `pub-ready`, and read
  [`docs/map/territory/release.md`](docs/map/territory/release.md).

## Comments

A comment is one of: a license header; behaviour forced by an outside
dependency, platform, vendor or protocol we cannot reshape (Rust's `SAFETY:` on
`unsafe` is one); a tool directive; a doc comment on a public API; an issue or
RFC link for a constraint the code cannot express. Nothing else: a surprise in
our own code is fixed, not explained.

A measured value, an outside constraint and the reason behind a design judgement
go to the territory note under `docs/map/`. Where none seems to hold it, search
the folder and the code symbol first; only then start a new note, named for what
the system does there, not for the file. A workaround's reason goes nowhere: the
workaround is fixed. History goes to the commit message. Comments written before
this rule may still carry what the map keeps: never delete one whose content the
map does not yet hold — move it there first.

The refactoring standard is `docs/agents/refactoring.md`; `check-it`'s
refactoring reviewer reads it.

## Territory map

Before designing a change, open [`docs/map/README.md`](docs/map/README.md) and
the territories it touches; follow their `## Blast radius` and invariant links.
After it lands, update the notes it made false. When a comment's why has no note,
or a fix reveals a fact, read the hub's `## Adding a note`.

## Identity & invariants (the boundary)

- **The widget owns** the field, its status/caps-lock warning, and the
  tooltip/message layout. **The caller owns** the `TextEditingController` and the
  entered value.
- **In `lib/`, only `KeyboardInputMonitor` imports `flutter_ime`.**
- **`just_tooltip` and `flutter_ime` are read from their real source** at the
  resolved version, not from pub docs.
- **Names are contracts.** A public rename or meaning change is grilled before code.

## Agent skills

### Issue tracker
GitHub issues in this repo. See `docs/agents/issue-tracker.md`.

### Triage labels
Canonical triage roles map 1:1 to identically-named labels. See
`docs/agents/triage-labels.md`.

### Domain docs
Single-context layout. See `docs/agents/domain.md`.
