This trigger moves the camera to a set position or to a position from the camera's position.

---

### X
Horizontal position.

### Y
Vertical position.

### Angle
Rotational position.

### Position Mode
How the system will use these values.
- Absolute `absolute` - Moves the camera's position to the `x` and `y` coordinates.
- Relative `relative` (default) - Moves the camera's position by `x` and `y` units relative to the camera's current position.

### Duration
How long this trigger will last.

### Easing Type
How the character will be moved. See https://easings.net/ for an idea as to how this works.<br>
Sinusoidal is the default easing type.

### Easing Direction
How much the easing will affect the movement.
- In `in` - The easing effect occurs **at the start** of the trigger.
- Out `out` - The easing effect occurs **at the end** of the trigger.
- In and Out `inOut` (default) - The easing effect occurs **both at the start and the end** of the trigger.