Applying filters are done through triggers in the timeline.

<img alt="image" src="https://github.com/user-attachments/assets/fbd854a9-cbc1-4121-9b8e-22bb37c72e27" />

Currently, there are three sub-groups of filter triggers:
- **Character**: These are prefixed with `Character Filter`. They are used to apply filters to characters.
- **Prop**: These are prefixed with `Prop Filter`. They are used to apply filters to props.
- **World / Background**: These are prefixed with `Filter` alone. They are used to apply filters to the world view or the background.

## Available Filters

| Filter | Short Description | Image Example |
| ------ | ----------------- | ------------- |
| [Blur](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/blur) | Applies a Gaussian blur to the object. | <img alt="image" src="https://github.com/user-attachments/assets/280bbff6-628f-4356-922f-5e10ca9b5eaf" /> |
| [Brightness](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/brightness) | Applies a linear multiplier value to the object, making it brighter or darker. | <img alt="image" src="https://github.com/user-attachments/assets/864379ba-c9a8-4f3e-90cf-d68f71570ab5" /> |
| [Contrast](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/contrast) | Adjusts the contrast of the object. | <img alt="image" src="https://github.com/user-attachments/assets/5bc8f65f-8e32-414e-9564-0dd43516db40" /> |
| [Saturate](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/saturate) | Adjusts the object to be super-saturated or desaturated. | <img alt="image" src="https://github.com/user-attachments/assets/5bd0587d-cb00-4111-b6f0-c4c0f97de7fc" /> |
| [Hue Rotate](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/hue-rotate) | Adjusts the hue of the object. Moreover, it rotates the hue. | <img alt="image" src="https://github.com/user-attachments/assets/4e862c78-d117-4ee0-931d-9e5f4b9c7497" /> |
| [Invert](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/invert) | Adjusts the object to invert all color. | <img alt="image" src="https://github.com/user-attachments/assets/fec19ba4-52a5-4e4d-b722-a60aed0189c1" /> |
| [Grayscale](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/grayscale) | Adjusts the object to lose all color. | <img alt="image" src="https://github.com/user-attachments/assets/d94eb661-daaf-49cc-9df5-2dd6b414aa05" /> |
| [Drop Shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/drop-shadow) | Apply a drop shadow effect to an object. Only available for **Character**s and **Prop**s. | <img alt="image" src="https://github.com/user-attachments/assets/2d144f36-d899-4ccd-84eb-24e25d21a9e5" /> |
| [Sepia](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/sepia) | Adjusts the object to sepia, giving it a warmer or browner color. | <img alt="image" src="https://github.com/user-attachments/assets/9ed08c1b-978d-4c39-b5f0-04747f87c6f9" /> |
| Noise | Apply a grain / noise filter. Only available for **World / Background**. | <img alt="image" src="https://github.com/user-attachments/assets/fab0f18e-bc6a-471a-86bb-dea319a69931" /> |

Clicking on a Filter's name will take you to the MDN documentation (except for Noise, which is a custom filter).

## Setting Transition

For filters, there is no way to set a duration for each trigger to transition to. Every filter **shares a transition time, easing type, and easing direction**.

You can set the overall filter transition through the triggers that have `Set Transition` in their names.