Applying filters are done through triggers in the timeline.

Currently, there are three sub-groups of filter triggers:
- **Character**: These are prefixed with `Character Filter`. They are used to apply filters to characters.
- **Prop**: These are prefixed with `Prop Filter`. They are used to apply filters to props.
- **World / Background**: These are prefixed with `Filter` alone. They are used to apply filters to the world view or the background.

## Available Filters

| Filter | Short Description |
| ------ | ----------------- |
| [Blur](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/blur) | Applies a Gaussian blur to the object. |
| [Brightness](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/brightness) | Applies a linear multiplier value to the object, making it brighter or darker. |
| [Contrast](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/contrast) | Adjusts the contrast of the object. |
| [Saturate](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/saturate) | Adjusts the object to be super-saturated or desaturated. |
| [Hue Rotate](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/hue-rotate) | Adjusts the hue of the object. Moreover, it rotates the hue. |
| [Invert](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/invert) | Adjusts the object to invert all color. |
| [Grayscale](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/grayscale) | Adjusts the object to lose all color. |
| [Drop Shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/drop-shadow) | Apply a drop shadow effect to an object. Only available for **Character**s and **Prop**s. |
| [Sepia](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/sepia) | Adjusts the object to sepia, giving it a warmer or browner color. |

Clicking on the Filter's name will take you to the MDN documentation for further information.

## Setting Transition

For filters, there is no way to set a duration for each trigger to transition to. Every filter **shares a transition time, easing type, and easing direction**.

You can set the overall filter transition through the triggers that have `Set Transition` in their names.