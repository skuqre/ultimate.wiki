Moves a character to a new position and/or rotation over time.

| Field | Key | Default | Description |
|-------|-----|---------|-------------|
| Character | `character` | - | The character to move. |
| X | `x` | `0` | Target horizontal position, in pixels. |
| Y | `y` | `0` | Target vertical position, in pixels. |
| Angle | `angle` | `0` | Target rotation, in degrees. |
| Position Mode | `mode` | `relative` | `relative` offsets from the character's current position; `absolute` moves to an exact position in the world. |
| Duration | `duration` | `1.0` | How long the movement takes, in seconds. |
| Easing Type | `easeType` | `Sinusoidal` | The easing curve to use for the movement. |
| Easing Direction | `easeDirection` | `InOut` | Whether the easing applies at the start, end, or both. |
