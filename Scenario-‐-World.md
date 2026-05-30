## Introduction
The Scenario world is... well, where everything happens. Characters and props are placed in the Scenario world. The Scenario world also has a camera which you can move, and the characters and props will move with it as well.

In the Scenario world, the center is at (`960`, `540`).

### Inspector Properties

### Identity & Appearance
| Property | Description |
|----------|-------------|
| `Scenario Name` | The name of your Scenario. Currently unused as of `v1.6.0-indev` but will be used in a later feature. |
| `Widescreen` | Toggle your scenario to occupy more of the screen space by reducing the amount of letterboxing. |

### Camera
| Property | Unit | Description |
|----------|------|-------------|
| `Initial Camera X` | px | Starting horizontal position of the camera in the Scenario world. |
| `Initial Camera Y` | px | Starting vertical position of the camera in the Scenario world. |
| `Initial Camera Zoom` | multiplier | Starting camera zoom. A value of `2` means twice the normal camera zoom. |
| `Initial Camera Rotate` | degrees | Starting rotation/orientation of the camera. |

### Background
| Property | Unit | Description |
|----------|------|-------------|
| `Initial BG X` | px | Starting horizontal position of the background in the Scenario world. |
| `Initial BG Y` | px | Starting vertical position of the background in the Scenario world. |
| `Initial BG Scale` | multiplier | Starting size multiplier of the background. A value of `2` means twice the normal size. |
| `Initial BG Rotate` | degrees | Starting rotation/orientation of the background. |
| `Initial BG Scroll Factor X` | multiplier | How much the background moves with the camera horizontally. When it is at `0.1`, the background will horizontally move 10% of how much the camera moves horizontally. |
| `Initial BG Scroll Factor Y` | multiplier | How much the background moves with the camera vertically. When it is at `0.1`, the background will vertically move 10% of how much the camera moves vertically. |
| `Initial BG Scroll Factor Scale` | multiplier | How much the background scales with the camera when zooming. When it is at `0.1`, the background will scale 10% of how much the camera zooms. |