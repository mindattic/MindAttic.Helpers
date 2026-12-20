---
codex: 1
project: MindAttic.Helpers
code: M.HELP
layer: stories
status: living
updated: 2026-10-03
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# MindAttic.Helpers — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Epic A — Deterministic abstract art
Helper: [`AbstractArtGenerator`](BIBLE.md#M.HELP-§4).

- **M.HELP-US-A1 ✅** As a developer, I can turn any string seed into a stable SVG so the
  same slug always renders the same fingerprint art. *Given a seed, When I call
  `Svg(seed)` (or `DataUri(seed)`) twice, Then I get identical output.*
  *(verified by `Svg_IsDeterministicForTheSameSeed`.)*
- **M.HELP-US-A2 ✅** As a developer, distinct seeds give me visibly distinct art, so
  different personas/projects don't collide. *Given two different seeds, When I
  generate art, Then the SVGs differ.* *(verified by `DifferentSeeds_ProduceDifferentArt`.)*
- **M.HELP-US-A3 ✅** As a developer, the output is a well-formed 300×300 SVG with a
  palette gradient and a letter, so I can drop it straight into markup. *Given a seed,
  When I call `Svg`, Then it starts `<svg `, ends `</svg>`, contains a `<linearGradient`,
  the `viewBox="0 0 300 300"`, and a `</text>`.* *(verified by
  `Svg_IsWellFormedAndUsesAPaletteGradient`.)*
- **M.HELP-US-A4 ✅** As a web developer, I can get a base64 data URI that round-trips to
  the SVG, so I can use it directly in `<img src>`/CSS. *Given a seed, When I call
  `DataUri`, Then it starts `data:image/svg+xml;base64,` and decodes back to `Svg(seed)`.*
  *(verified by `DataUri_IsBase64SvgThatRoundTrips`.)*
- **M.HELP-US-A5 ✅** As a developer, I can override the overlaid initial letter, so an
  opaque slug can still show a display-name initial. *Given a seed and `initial: 'M'`,
  When I generate, Then the SVG contains `>M</text>`.* *(verified by
  `Initial_OverridesTheOverlaidLetter`.)*
- **M.HELP-US-A6 ✅** As a developer, the letter defaults to the seed's first
  alphanumeric (or `?` if none), so I get a sensible glyph for free. *Given seed
  `persona-0500`/`---`, When I generate, Then the SVG contains `>P</text>`/`>?</text>`.*
  *(verified by `Initial_DefaultsToFirstAlphanumericOfSeed`.)*
- **M.HELP-US-A7 ✅** As a maintainer, the curated palette set stays exactly 16 colour
  triples, so the house style is preserved. *Given `Palettes`, When inspected, Then it
  has 16 entries each of length 3.* *(verified by `Palettes_AreSixteenTriples`.)*

## Epic B — π to N places with a memory guard
Helper: [`PiHelper`](BIBLE.md#M.HELP-§4).

- **M.HELP-US-B1 ✅** As a developer, requesting 0 places gives me a bare `"3"`, so the
  zero edge is well-defined. *Given `Calculate(0)`, Then Value is `"3"`,
  DecimalPlacesProduced is 0, and it did not stop for memory.* *(verified by
  `Calculate_ZeroPlaces_IsBareThree`.)*
- **M.HELP-US-B2 ✅** As a developer, I get the correct digits of π for a small request,
  formatted `3.1415…`. *Given `Calculate(4)`, Then Value is `"3.1415"` and 4 places
  were produced.* *(verified by `Calculate_FourPlaces_Is3Point1415`.)*
- **M.HELP-US-B3 ✅** As a developer, longer requests match a known reference of π, so
  correctness holds at scale. *Given `Calculate(99)`, Then Value equals the 99-place
  reference, 99 places, no memory stop.* *(verified by
  `Calculate_NinetyNinePlaces_MatchesKnownPi`.)*
- **M.HELP-US-B4 ✅** As a developer, the computation is deterministic. *Given two
  `Calculate(250)` runs, Then their Values are equal.* *(verified by
  `Calculate_IsDeterministic`.)*
- **M.HELP-US-B5 ✅** As a developer, a longer run extends a shorter one (every π prefix
  is a prefix of a longer π). *Given `Calculate(500)` and `Calculate(200)`, Then the
  500-run starts with the 200-run.* *(verified by `Calculate_LongerRunExtendsTheShorterOne`.)*
- **M.HELP-US-B6 ✅** As a developer, I can disable the guard to compute the full count.
  *Given `Calculate(1000, minFreeMemoryFraction: 0)`, Then 1000 places, no memory stop.*
  *(verified by `Calculate_GuardDisabled_ProducesEveryRequestedPlace`.)*
- **M.HELP-US-B7 ✅** As an operator, an impossible memory threshold stops the run early
  (at the check interval) with a still-correct prefix, so a huge request can't OOM the
  box. *Given `Calculate(100_000, minFreeMemoryFraction: 1.0)`, Then it stopped for
  memory at `MemoryCheckInterval` places with a correct π prefix.* *(verified by
  `Calculate_ImpossibleMemoryThreshold_StopsEarly`.)*
- **M.HELP-US-B8 ✅** As a developer, bad arguments throw, so misuse fails fast. *Given
  `Calculate(-1)` or an out-of-range `minFreeMemoryFraction`, Then
  `ArgumentOutOfRangeException`.* *(verified by `Calculate_RejectsNegativePlaces`,
  `Calculate_RejectsOutOfRangeThreshold`.)*

## Epic C — Library hygiene
- **M.HELP-US-C1 🟡** As a consumer, the package carries zero third-party runtime
  dependencies (M.HELP-LAW-1). *Asserted by inspection of `MindAttic.Helpers.csproj`
  (no runtime `PackageReference`); not yet locked by an automated test.*
- **M.HELP-US-C2 🟡** As a consumer, every public member has XML docs
  (`GenerateDocumentationFile=true`). *Asserted by a clean build with the flag on; not
  yet enforced as a warning-as-error gate.*

## Priority backlog
1. **M.HELP-US-C1 → ✅**: add a test (or `doctor` check) asserting the library project
   declares no runtime `PackageReference`, to lock M.HELP-LAW-1.
2. **M.HELP-US-C2 → ✅**: enable `TreatWarningsAsErrors` (or a doc-coverage check) so
   missing XML docs fail the build.
3. ⬜ Future helpers: each new helper arrives as an Epic with stories that each cite a
   verifying NUnit test before flipping to ✅.

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| M.HELP-T1 | 2026-10-12 | docs | closed | Start the permanent ticket log in USER_STORIES.md | — |
| M.HELP-T2 | 2026-10-15 | chore | closed | Remove duplicate command copies (/deploy, /quickload, /quicksave) now centralized at the user level (~/.claude/commands) | M.FLOW-T14 |
| M.HELP-T3 | 2026-10-16 | chore | closed | install.ps1 adds this repo's 8 .prose/commands stubs for the shared global commands, so any LLM client finds them | mindattic-agent-standard/install.ps1 run 2026-10-16 |
| M.HELP-T4 | 2026-10-16 | chore | closed | Bug hunt: run an exhaustive /bughunt over the whole repo and fix every real bug found (each fix under its own fix ticket), then hunt again; close this only when a full pass finds nothing | cf4384231a2944e8e01429ba6f8f6da1b6031948 |
| M.HELP-T5 | 2026-10-16 | chore | wont-do | Run the full unit test suite and fix every failure (each under its own fix ticket) until it passes; put the passing run in --ref. No test project: close this wont-do saying so | portfolio reset: repo-sweep test loop; tests run only on explicit owner request |
| M.HELP-T6 | 2026-10-16 | chore | wont-do | Clean up code and docs: remove dead code, stale comments and outdated or duplicated docs, and simplify where behaviour doesn't change (/simplify); tests stay green | portfolio reset: generic cleanup, audit nice-to-have |
| M.HELP-T7 | 2026-10-16 | docs | closed | Bring README.md up to date with the code as it is now (what it is, setup, usage, commands, current state), following codex-standard/README-STYLE.md; README.htm regenerated if the repo has one | already done: README.md current (AsciiChart, AsciiCandleChart, BrailleCanvas, AsciiMockup, ascii-align) |
| M.HELP-T8 | 2026-10-16 | docs | closed | Update USER_STORIES.md | — |
| M.HELP-T9 | 2026-10-19 | chore | wont-do | Convert tracked source files to LF line endings via .gitattributes, per HOUSE-LAW-13 (low priority) | — |
| M.HELP-T10 | 2026-10-20 | docs | closed | Publish MindAttic.Helpers docs to GitHub Pages via the shared Agency DocFX pipeline: run adopt-docs-site.ps1 (README.md as home page, docs/*.md as articles, API reference only where the code builds in CI), enable Pages with build_type=workflow, set the repo homepage URL, retire tools/build-readme.ps1 and README.htm, confirm the docs Actions run is green and https://mindattic.github.io/MindAttic.Helpers/ returns 200. Depends on MAT-T8. | — |
| M.HELP-T11 | 2026-10-22 | docs | closed | Update USER_STORIES.md | — |
| M.HELP-T12 | 2026-10-24 | docs | closed | Update USER_STORIES.md | — |
| M.HELP-T13 | 2026-10-30 | feature | closed | AsciiAligner: port ascii_align.py into MindAttic.Helpers.Ascii as a dependency-free C# library + dotnet-tool CLI wrapper | 4ee92ad |
| M.HELP-T14 | 2026-10-30 | feature | closed | AsciiChart: add a dependency-free ASCII bar-chart renderer to MindAttic.Helpers.Ascii (labeled horizontal bars, scaled to a max width, optional target-line marker), with NUnit coverage, for rendering data series/pacing graphs instead of hand-drawn ASCII art | 8789058 |
| M.HELP-T15 | 2026-10-30 | fix | closed | Fails on main: MindAttic.Helpers.Tests.AsciiChartTests.AnExplicitScaleMaxLeavesHeadroomPastTheLargestValue — 50/200 of a 10-wide bar rounds to 2.5 -> 3 Assert.That(filled, Is.EqualTo(3)) Expected: 3 But was: 2 (landed on main since the last green run: tickets M.HELP-T14, M.HELP-T13 in 8789058 Add AsciiChart: a dependency-free ASCII bar-chart renderer alongside AsciiAligner (M.HELP-T14); 4ee92ad Add MindAttic.Helpers.Ascii.AsciiAligner + ascii-align dotnet-tool wrapper (M.HELP-T13)) | passes on main@a9fac33 |
| M.HELP-T16 | 2026-10-30 | fix | closed | Fails on main: MindAttic.Helpers.Tests.AsciiChartTests.RightAlignsLabelsToTheWidestOne — Assert.That(lines[0][..barColumn].TrimStart(), Is.EqualTo("a".PadLeft(barColumn))) Expected string length 13 but was 2. Strings differ at index 0. Expected: " a" But was: "a " -----------^ (landed on main since the last green run: tickets M.HELP-T14, M.HELP-T13 in 8789058 Add AsciiChart: a dependency-free ASCII bar-chart renderer alongside AsciiAligner (M.HELP-T14); 4ee92ad Add MindAttic.Helpers.Ascii.AsciiAligner + ascii-align dotnet-tool wrapper (M.HELP-T13)) | 50ebb6d443c3c361e17d36e12a138592c620c263 |
| M.HELP-T17 | 2026-10-30 | fix | closed | Fails on main: MindAttic.Helpers.Tests.AsciiChartTests.MarkerOverlaysTheBarAtItsOwnPosition — ##### Assert.That(bar[4], Is.EqualTo('/')) Expected: '/' But was: '#' (landed on main since the last green run: tickets M.HELP-T14, M.HELP-T13 in 8789058 Add AsciiChart: a dependency-free ASCII bar-chart renderer alongside AsciiAligner (M.HELP-T14); 4ee92ad Add MindAttic.Helpers.Ascii.AsciiAligner + ascii-align dotnet-tool wrapper (M.HELP-T13)) | cf4384231a2944e8e01429ba6f8f6da1b6031948 |
| M.HELP-T18 | 2026-10-30 | feature | closed | AsciiCandleChart: aligned ASCII OHLC candle chart over labeled time sessions, with compressed gaps, volume pane, reference lines and time/session/day axes | — |
| M.HELP-T19 | 2026-10-30 | fix | closed | AsciiChartTests: 3 BarChart tests fail (label right-align, marker overlay, explicit scaleMax headroom) | already done: a9fac33 (rounding), 50ebb6d (label align), cf43842 (marker) |
| M.HELP-T20 | 2026-10-31 | feature | closed | Extract a shared BrailleCanvas primitive from AsciiCandleChart; add a general-purpose AsciiMockup wireframe renderer on top of it | c87e901 |
| M.HELP-T21 | 2026-11-02 | docs | closed | Adopt MindAttic.Agency docs-site pipeline, publish README to GitHub Pages (HOUSE-LAW-14) | — |
| M.HELP-T22 | 2026-11-02 | fix | closed | Bughunt sweep, two passes: find and fix real bugs across tracked source (user request 2026-11-02) | — |
| M.HELP-T23 | 2026-11-02 | fix | closed | Command pointer in .agent/commands said a literal $source instead of its legacy path (install.ps1 escaping bug fixed in MAT-T84); point it at the real source, or the global command when the project copy is gone | — |
| M.HELP-T24 | 2026-11-02 | fix | closed | Fix the open items the 2026-11-02 bughunt left for decision (AsciiChart invariant culture, AbstractArtGenerator vs mindattic.com JS) | — |
| M.HELP-T25 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and regenerated docs/USER_STORIES.md left uncommitted by the session crash | — |
| M.HELP-T26 | 2026-11-10 | chore | closed | Adopt the shared docs-site pipeline: turn on GitHub Pages | — |
| M.HELP-T27 | 2026-11-17 | docs | closed | Update USER_STORIES.md | — |
| M.HELP-T28 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: open-ended bughunt with no concrete defect |
| M.HELP-T29 | 2026-11-27 | feature | closed | The helpers library and its ascii-align tool are consumable from the local feed | children done |
| M.HELP-T30 | 2026-11-27 | feature | closed | MindAttic.Helpers 1.0.0 on C:\LocalNuGet | children done |
| M.HELP-T31 | 2026-11-27 | chore | closed | Pack MindAttic.Helpers 1.0.0 (library, with XML docs) to C:\LocalNuGet; it is not on the feed today | packed: MindAttic.Helpers.1.0.0.nupkg (C:\LocalNuGet), verified XML docs present (lib/net10.0/MindAttic.Helpers.xml inside nupkg) + scratch console-app restore/build succeeded |
| M.HELP-T32 | 2026-11-27 | feature | closed | The ascii-align dotnet tool installs from the local feed | children done |
| M.HELP-T33 | 2026-11-27 | chore | closed | Pack MindAttic.Helpers.Ascii.Tool to C:\LocalNuGet and document in docs/overview.md how to install it with dotnet tool install --global --add-source C:\LocalNuGet | 7ddcb27 |
| M.HELP-T34 | 2026-11-27 | feature | wont-do | MS-53 check #2 (exists) fails: MindAttic.Helpers.1.0.0.nupkg in C:\LocalNuGet | portfolio reset: covered by the milestone's own tasks; the check passes when they are done (steward does not re-propose a declined check ticket) |
| M.HELP-T35 | 2026-11-29 | feature | closed | Replace the README-rendered GitHub Page with a marketing brochure (.github/brochure.json, shared Agency generator, MAT-T356) | 51e8162 |
| M.HELP-T36 | 2026-11-29 | chore | closed | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| M.HELP-T37 | 2026-11-30 | feature | closed | Built: Helper library | built: see docs/SPEC.md |
| M.HELP-T38 | 2026-11-30 | feature | closed | Deterministic generators | built |
| M.HELP-T39 | 2026-11-30 | feature | closed | As a web app, AbstractArtGenerator.DataUri(seed) returns the same SVG art as mindattic.com for the same seed | built: MindAttic.Helpers/AbstractArtGenerator.cs |
| M.HELP-T40 | 2026-11-30 | feature | closed | As a caller, PiHelper.Calculate(n) returns pi to n places with a best-effort memory guard | built: MindAttic.Helpers/PiHelper.cs |
| M.HELP-T41 | 2026-11-30 | feature | closed | Text alignment, charts and mockups | built |
| M.HELP-T42 | 2026-11-30 | feature | closed | Membrane proven: MindAttic.Helpers 1.0.0 (library+XML docs) and ascii-align (global tool) both install from C:\LocalNuGet alone, via one joined consumer flow | membrane: library+tool both restored/installed from C:\LocalNuGet only, run recorded in close note |
| M.HELP-T43 | 2026-12-01 | feature | closed | Build settings, run menu and the Codex docs pipeline that keep the repo buildable and documented | built: Directory.Build.props, run.ps1, tools/codex.ps1, .claude/hooks/inject-digest.ps1 |
| M.HELP-T44 | 2026-12-01 | feature | closed | As a developer, Directory.Build.props sets shared build settings (nullable, warnings-as-errors, package metadata) and run.ps1/run.bat give the repo the standard Redeploy/Run Debug/Run Release menu | built: Directory.Build.props, run.ps1 |
| M.HELP-T45 | 2026-12-01 | feature | closed | As an agent, tools/codex.ps1 doctor validates the Codex canon and tools/codex.ps1 digest regenerates docs/BIBLE.digest.md, which .claude/hooks/inject-digest.ps1 injects as authoritative SessionStart context | built: tools/codex.ps1, .claude/hooks/inject-digest.ps1 |
| M.HELP-T46 | 2026-12-03 | fix | closed | Use the Release folder: one flat Release deploy, no C:\Apps or Debug/Release paths (MAT-T550) | 823141e |
| M.HELP-T47 | 2026-12-03 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| M.HELP-T48 | 2026-12-03 | chore | closed | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | children done |
