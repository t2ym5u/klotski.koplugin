# Changelog

All notable changes to this project will be documented in this file.

## [1.4.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.4.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) now reach the grid lines and the block outlines. Thin grid lines
  draw exactly as before.

## [1.4.0] - 2026-12-09

### Added
- Records (menu → Records): levels solved, best time per difficulty and
  the streak of days with a level solved, without a hint or the solution.
- The Dashboard marks the Daily Challenge done once today's level is
  solved, rather than as soon as it is opened.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.3.9] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.3.8] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.3.7] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.3.6] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.3.5] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.3.4] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.3.3] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.3.2] - 2026-11-18

### Fixed
- Tapping a block shows the selection at once, and so does a swipe that
  cannot move it.

## [1.3.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.3.0] - 2026-11-04

### Added
- Levels solved in the optimal number of moves now get a star: the *Level* list shows ★
  for a level solved in its optimal number of moves without a hint, ✓ for any other solve,
  and the *Difficulty* menu shows "Solved: x/y · minimum: z". A later
  solve in the optimal number of moves turns a ✓ into a ★; a slower one never takes a
  ★ away. Levels solved before this version keep their ✓.
- A win that used a hint (even one only shown, not played) now says so
  instead of claiming the optimum: hints follow an optimal solution, so they
  don't earn the star.

## [1.2.1] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.2.0] - 2026-11-04

### Changed
- Hints and "Show solution" from the start of a level are now instant: every
  level ships with its optimal solution, so the first hint (and every hint
  that follows it) no longer searches. On the largest levels the first hint
  went from up to ~0.1 s on a desktop (~2.5 s on a Kobo) to about 1 ms. The
  hints are exactly the same moves as before.
- After you leave the suggested path, a hint still searches from your
  position (behind the progress bar when it takes a moment), as before.
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.
- Uses less memory: the level bank loads when the game opens and is freed
  when it closes.

## [1.1.0] - 2026-11-04

### Changed
- Hints and "Show solution" search about twice as fast: a layout and its
  mirror image are now one position for the solver (they are the same number
  of moves from the exit). The slowest first hint went from ~0.24 s to
  ~0.11 s on a desktop, i.e. from ~5 s to ~2.5 s on a Kobo; most take well
  under a second. Hints stay optimal (checked on 4,800 positions), though
  when two moves are equally good the one suggested may differ.
- A hint that needs a search shows a progress bar when it takes a moment.
- Following the hints, undoing back along them or restarting no longer
  searches again.

## [1.0.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-11-02

### Added
- First release: the classic sliding-block puzzle (Klotski, « L'Âne rouge »)
  on a 4×5 tray. Bring the big 2×2 block down to the gap in the bottom wall
  by sliding the other blocks out of its way.
- One move is one block going anywhere it can reach, even round a corner;
  moving the same block again straight after is the same move. The optimum
  of every level is counted that way (the Red Donkey: 81 moves).
- Classics: the Red Donkey and three other traditional openings, plus the
  four hardest starts the generator found (up to 138 moves).
- 1600 generated levels, 400 per difficulty, graded by their optimal number
  of moves: Easy (5–15), Medium (16–35), Hard (36–60) and Expert (61–138).
  Every level is checked to be solvable in exactly its stated optimum.
- Tap a block, then tap one of the dotted squares it can reach; or swipe a
  block to slide it straight as far as it goes.
- Moves counter against the optimum, Undo, Restart, timer and auto-save.
- Hint (two taps: mark the block and its destination, then play it), always
  along an optimal solution from the current position.
- Show solution: step through an optimal solution, forwards and back.
- "New game" opens the next unsolved level; a level picker and solved
  counts per difficulty; a Daily Challenge.
