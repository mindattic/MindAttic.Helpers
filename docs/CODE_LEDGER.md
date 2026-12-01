# Code ledger: MindAttic.Helpers

Every tracked source file and the ticket in this repo's tree that accounts for it (MAT-T484; method:
`mindattic-agent-standard/docs/build-up.md`). Regenerate with
`tickets ledger MindAttic.Helpers`. Rows marked `assigned`
are written by agents and kept on regeneration; a folder row (ending in `/`) covers every file under it.

**Accounted: 19 of 19 files (100%).** Unseated: 0. Unaccounted: 0.

## Assigned

| Path | Ticket | How | Note |
|---|---|---|---|
| `.claude/hooks/inject-digest.ps1` | M.HELP-T45 | assigned | built story filed for the Codex docs pipeline |
| `Directory.Build.props` | M.HELP-T44 | assigned | built story filed for repo build settings |
| `MindAttic.Helpers.Tests/AbstractArtGeneratorTests.cs` | M.HELP-T39 | assigned | tests proving the seated story |
| `MindAttic.Helpers.Tests/PiHelperTests.cs` | M.HELP-T40 | assigned | tests proving the seated story |
| `MindAttic.Helpers/AbstractArtGenerator.cs` | M.HELP-T39 | assigned | seated built story already covers it; no commit named the ticket in its subject |
| `MindAttic.Helpers/PiHelper.cs` | M.HELP-T40 | assigned | seated built story already covers it; history only credited the bughunt fix (M.HELP-T22), not the behaviour (R12) |
| `run.ps1` | M.HELP-T44 | assigned | built story filed for the run menu; history credited MAT-T304, a cross-repo rollout ticket in another repo's tree, not this repo's own story |
| `tools/codex.ps1` | M.HELP-T45 | assigned | built story filed for the Codex docs pipeline; history credited M.FLOW-T53 (now M.TIX-T53), an unrelated workspace-wide rename that touched the same commit |

## Every file

| Path | Status | Ticket | From | Other tickets in its history |
|---|---|---|---|---|
| `.claude/hooks/inject-digest.ps1` | accounted | M.HELP-T45 | assigned |  |
| `Directory.Build.props` | accounted | M.HELP-T44 | assigned |  |
| `MindAttic.Helpers.Ascii.Tool/Program.cs` | accounted | M.HELP-T13 | history | M.HELP-T13 |
| `MindAttic.Helpers.Tests/AbstractArtGeneratorTests.cs` | accounted | M.HELP-T39 | assigned |  |
| `MindAttic.Helpers.Tests/AsciiAlignerTests.cs` | accounted | M.HELP-T13 | history | M.HELP-T13 |
| `MindAttic.Helpers.Tests/AsciiCandleChartTests.cs` | accounted | M.HELP-T18 | history | M.HELP-T18 |
| `MindAttic.Helpers.Tests/AsciiChartTests.cs` | accounted | M.HELP-T14 | history | M.HELP-T14 |
| `MindAttic.Helpers.Tests/AsciiMockupTests.cs` | accounted | M.HELP-T20 | history | M.HELP-T20 |
| `MindAttic.Helpers.Tests/BrailleCanvasTests.cs` | accounted | M.HELP-T20 | history | M.HELP-T20 |
| `MindAttic.Helpers.Tests/PiHelperTests.cs` | accounted | M.HELP-T40 | assigned |  |
| `MindAttic.Helpers/AbstractArtGenerator.cs` | accounted | M.HELP-T39 | assigned |  |
| `MindAttic.Helpers/Ascii/AsciiAligner.cs` | accounted | M.HELP-T13 | history | M.HELP-T13 |
| `MindAttic.Helpers/Ascii/AsciiCandleChart.cs` | accounted | M.HELP-T20 | history | M.HELP-T20 M.HELP-T18 |
| `MindAttic.Helpers/Ascii/AsciiChart.cs` | accounted | M.HELP-T14 | history | M.HELP-T14 |
| `MindAttic.Helpers/Ascii/AsciiMockup.cs` | accounted | M.HELP-T20 | history | M.HELP-T20 |
| `MindAttic.Helpers/Ascii/BrailleCanvas.cs` | accounted | M.HELP-T20 | history | M.HELP-T20 |
| `MindAttic.Helpers/PiHelper.cs` | accounted | M.HELP-T40 | assigned |  |
| `run.ps1` | accounted | M.HELP-T44 | assigned |  |
| `tools/codex.ps1` | accounted | M.HELP-T45 | assigned |  |
