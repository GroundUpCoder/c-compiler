# magicpoint-slides — the deck workshop

This folder is the **magicpoint-slides** cc project. Your job here is to
**author and edit MagicPoint decks** (`.mgp` files) — nothing else. The heavy
machinery (the C compiler, gucOS, the magicpoint renderer source) lives above
this folder; you touch it only if a deck needs it.

## Where you are

- **cwd / project root:** `~/git/wt-mgp-workshop/vendor/magicpoint/decks`
  (this folder), inside the **`wt-mgp-workshop`** git worktree of the
  `c-compiler` repo.
- **Branch:** `mgp-workshop`. All workshopping commits land here; the branch is
  **merged back to `c-compiler` `main` later** — so keep commits deck-focused
  and clean.
- **The repo is bigger than this folder.** Git operations act on the whole
  worktree (`~/git/wt-mgp-workshop`), not just `decks/`. Scope your commits to
  the deck files you actually changed.

## The decks

- `talks/posix-on-wasm.mgp` — the **"POSIX on WebAssembly"** talk deck (the
  primary workshop target).
- `tutorial/01…10-*.mgp` — the 10-part learn-MagicPoint tutorial series.
- `align · backgrounds · bullets · colors · effects · images · text .mgp` —
  single-topic feature-demo decks.
- Scratch/WIP lives in `~/git/wt-mgp-workshop/workshop/` (untracked) — use it
  for throwaway experiments so it never pollutes a commit.

`.mgp` is plain-text MagicPoint source: directive lines start with `%`
(`%page`, `%size`, `%center`, `%fore`, `%image`, `%cont`, …); everything else is
slide body text. Read a sibling deck before inventing directives — match the
idioms already in use.

## Workflow

1. Edit the `.mgp` file(s) directly.
2. Commit with a deck-scoped message (`git -C ~/git/wt-mgp-workshop add <deck>`
   then commit). Keep unrelated files out of the commit.
3. Merge back to `main` is a **later, deliberate step** — do not push to `main`
   from here. When it's time, it's a deck-only merge/cherry-pick onto
   `c-compiler` `main`.
4. Rendering a deck to check it: the magicpoint sources are at
   `~/git/wt-mgp-workshop/vendor/magicpoint/` (there's a `build-native.sh` +
   native reference build if that commit is present on this branch). Don't build
   toolchains ad hoc for a text edit — only render when you actually need to
   eyeball layout.

## Rules of the road

- **Blocked on a user decision → notify + end your turn.** If you're waiting on
  the user (e.g. "merge this deck to main y/n?"), surface it via the
  `PushNotification` tool with a one-line ask, then stop — don't idle.
- **Waiting on async work → register a wake and end your turn.** Never spin a
  background shell or a foreground poll loop to babysit another thread.

## Scope discipline

This is a **deck-authoring** context. If a task turns out to need real code
changes to the magicpoint renderer, the compiler, or gucOS — that's other
projects' work. Note it, and coordinate rather than reaching up out of this
folder to do it here.
