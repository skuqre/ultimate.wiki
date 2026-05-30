## Introduction
Characters are the main bones of a Scenario. Characters allow your writing to be said in a Scenario. They are added through the Character Panel at the top left of the main interface. There are no major differences in USC when it comes to the way the characters are imported; however when it is a custom character, some settings must be set for the character to work with USC properly.

## Inspector properties

### Identity & Appearance
| Property | Description |
|----------|-------------|
| `Character ID` | Automatically assigned when the character is imported. USC uses this ID to refer to the character in all operations. |
| `Name` | The character's display name. Automatically assigned, but you can edit it freely. |
| `Model Variant` | Some characters have a variant that shows or hides parts of the model (e.g. Anis: Sparkling Summer has a variant that includes her table). In Spine, this is called a *costume*, *outfit*, or *skin*. See the [Spine skins documentation](https://esotericsoftware.com/spine-skins). |

### Animation
| Property | Description |
|----------|-------------|
| `Initial Expression` | The animation to play when the Scenario starts. When set to `Automatic`, USC tries `idle`, `aim_idle`, then `cover_idle` in order and uses the first one found. |
| `Talk Start Animation` | The animation to play when this character begins talking. When set to `Automatic`, USC looks for `talk_start`. If not found, no animation plays. |
| `Talk End Animation` | The animation to play when this character stops talking. When set to `Automatic`, USC looks for `talk_end`. If not found, no animation plays. |

### Transforms
| Property | Unit | Description |
|----------|------|-------------|
| `Initial X` | px | Starting horizontal position in the Scenario world. |
| `Initial Y` | px | Starting vertical position in the Scenario world. |
| `Initial Scale` | multiplier | Starting size multiplier. A value of `2` means twice the normal size. |
| `Initial Rotate` | degrees | Starting rotation/orientation of the character. |
| `Initial Opacity` | 0 to 1 | Starting opacity. `1` is fully visible, `0` is fully transparent. |

### Hologram
| Property | Description |
|----------|-------------|
| `Hologram` | The toggle to set if a character is in a hologram or not. |
| `Hologram Direction` | The direction the hologram will adjust to. In the game, some holograms will be angled to a side. |
| `Hologram Stay in Place` | The toggle to enable or disable the floating motion holograms have. |
| `Hologram Offset X` | The horizontal position of the character **in the hologram**. |
| `Hologram Offset Y` | The vertical position of the character **in the hologram**. |
| `Hologram Scale` | The size multiplier of the character **in the hologram**. |

## Layers
In Spine, models are composed of individual attachments, bones, and meshes. The Layers area allows you to modify the color, size, and offset of these individual attachments to allow for more freedom.

JSON layer files exported through "Export Layers" are USC-specific and will not work for other sites that have a different layer editor. NIKKE-DB has specific buttons (aptly named "Export NIKKE-DB Layers" and "Import NIKKE-DB Layers") to allow JSON layer files from NIKKE-DB.

