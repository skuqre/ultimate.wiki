## Introduction
The Scenario World is composed of layers that make up the scene. Here is what they are and what they do in order, from back to front.

## Layers
| Layer | Moves with | Description |
|-------|------------|-------------|
| Background | Background | The background layer. How much this layer moves is controlled by the World properties `BG Scroll Factor X`, `BG Scroll Factor Y`, and `BG Scroll Factor Scale`. |
| Props - Background | Background | The background layer for props. |
| Props - Back | Characters | The back layer for props. |
| Noise Filter - Background | - | (internal) The layer for the Noise Filter in the background. |
| Filters - Background | - | (internal) The layer for the other filters in the background. |
| Props - Behind | Characters | The behind layer for props. |
| Character | Characters | The layer for characters. |
| Props - Front | Characters | The front layer for props. This layer moves as much as the characters. |
| Noise Filter - World | - | (internal) The layer for the Noise Filter in the Scenario world. |
| Filters - World | - | (internal) The layer for the other filters in the Scenario world. |

_The `-` means those layers occupy the whole screen and is independent of any layer._

Filter layers affect everything that is behind them. For example, "Filters - Background" will affect the layers "Noise Filter - Background", "Props - Back", "Props - Background", and "Background". They also stack, so "Filters - World" affects EVERYTHING behind it.