Some undocumented keybinds for USC. Some keybinds need some fixing.

## Editor
- `Space`: Control entry playback
- `CTRL`+`D`: Duplicate after selected entry
  - When mouse is over the Dialogue Panel: Duplicate Dialogue Entry
  - When mouse is over the Character/Prop Panel: Duplicate Character
- `CTRL`+`C`: Copy selected to clipboard (each panel has separate clipboards)
  - When mouse is over the Dialogue Panel: Copy selected Dialogue Entry
  - When mouse is over the Timeline Panel: Copy selected Trigger
- `CTRL`+`V`: Paste from clipboard
  - When mouse is over the Dialogue Panel: Paste entry after Selected Entry
  - When mouse is over the Timeline Panel: Paste trigger at current time
- `CTRL`+`M`: Create Dialogue Entry
  - While holding `SHIFT`: Create a Speech-type Dialogue Entry with the current amount of Dialogue Entries in the list as its content
- `CTRL`+`S`: Save Scenario
- `CTRL`+`Z`: Experimental Undo
- `CTRL`+`Y`: Experimental Redo
- `CTRL`+`TAB`: Temporarily fullscreen the viewport
- `CTRL`+`SHIFT`+`T`: Start tutorial

## Timeline
*When no triggers are selected*
- `,`: Move current playback time back 1 tick (0.0666666667 seconds)
- `.`: Move current playback time forward 1 tick (0.0666666667 seconds)
- `←`: Move current playback time back 1 second
  - While holding `CTRL`: multiply by Fine Snap Factor
  - While holding `SHIFT`: divide by Fine Snap Factor
  - While holding both `CTRL` and `SHIFT`: Set current playback time to 0
- `→`: Move current playback time forward 1 second
  - While holding `CTRL`: multiply by Fine Snap Factor
  - While holding `SHIFT`: divide by Fine Snap Factor
  - While holding both `CTRL` and `SHIFT`: Set current playback time to end of playback time

*When a trigger is selected*
- `,`: Move trigger time position back 1 tick (0.0666666667 seconds)
- `.`: Move trigger time position forward 1 tick (0.0666666667 seconds)
- `←`: Move trigger time position back 1 second
  - While holding `CTRL`: multiply by Fine Snap Factor
  - While holding `SHIFT`: divide by Fine Snap Factor
  - While holding both `CTRL` and `SHIFT`: Set trigger time position to 0
- `→`: Move trigger time position forward 1 second
  - While holding `CTRL`: multiply by Fine Snap Factor
  - While holding `SHIFT`: divide by Fine Snap Factor
  - While holding both `CTRL` and `SHIFT`: Set trigger time position to end of playback time accounting for trigger duration (if applicable)
- `↑`: Move trigger up 1 track
- `↓`: Move trigger down 1 track

## Choices
All of the possible keybinds: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `0`, `q`, `w`, `e`, `r`, `t`, `y`, `u`, `i`, `o`, `p`, `a`, `s`, `d`, `f`, `g`, `h`, `j`, `k`, `l`, `z`, `x`, `c`, `v`, `b`, `n`, `m`

## Presenting
- `Space`:
  - Hold: Activate Fast Forward
  - Tap: Progress Scenario
