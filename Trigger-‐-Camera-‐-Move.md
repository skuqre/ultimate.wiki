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
- Absolute - Moves the camera's position to the X and Y coordinates.
- Relative (default) - Moves the camera's position by X and Y units relative to the camera's current position.

### Duration
How long this trigger will last.

### Easing Type
How the character will be moved. See https://easings.net/ for an idea as to how this works.<br>
Sinusoidal is the default easing type.

### Easing Direction
How much the easing will affect the movement.
- In - The easing effect occurs **at the start** of the trigger.
- Out - The easing effect occurs **at the end** of the trigger.
- In and Out (default) - The easing effect occurs **both at the start and the end** of the trigger.