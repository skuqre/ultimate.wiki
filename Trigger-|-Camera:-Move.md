This trigger moves the camera to a set position or to a position from the camera's position.

---

### X `x` (float)
Horizontal position.

### Y `y` (float)
Vertical position.

### Angle `angle` (float)
Rotational position.

### Position Mode `mode`
How the system will use these values.
- Absolute `absolute` - Moves the camera's position to the `x` and `y` coordinates.
- Relative `relative` (default) - Moves the camera's position by `x` and `y` units relative to the camera's current position.

### Duration `duration` (float)
How long this trigger will last.

### Easing Type `easeType`
How the character will be moved. See https://easings.net/ for an idea as to how this works.<br>
Sinusoidal is the default easing type.

### Easing Direction `easeDirection`
How much the easing will affect the movement.
- In `in` - The easing effect occurs **at the start** of the trigger.
- Out `out` - The easing effect occurs **at the end** of the trigger.
- In and Out `inOut` (default) - The easing effect occurs **both at the start and the end** of the trigger.