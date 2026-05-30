## Introduction
The Scenario World is composed of layers that make up the scene. Here is what they are and what they do in order, from back to front.

## Layers
| Layer | Description |
|-------|-------------|
| Background | The background layer. How much this layer moves is controlled by the World properties `BG Scroll Factor X`, `BG Scroll Factor Y`, and `BG Scroll Factor Scale`. |
| Props - Background | The background layer for props. This layer moves as much as the Background layer. |
| Props - Back | The back layer for props. Props set to this layer will be put **behind** the characters, but move as much as the characters. |
| Noise Filter - Background | (internal) The layer for the Noise Filter in the background. |
| Filters - Background | (internal) The layer for the other filters in the background. |
| Character | The layer for characters. |
| Props - Front | The front layer for props. Props set to this layer will be put **in front** the characters, and move as much as the characters. |
| Noise Filter - World | (internal) The layer for the Noise Filter in the Scenario world. |
| Filters - World | (internal) The layer for the other filters in the Scenario world. |

Filter layers affect everything that is behind them. For example, "Filters - Background" will affect the layers "Noise Filter - Background", "Props - Back", "Props - Background", and "Background".