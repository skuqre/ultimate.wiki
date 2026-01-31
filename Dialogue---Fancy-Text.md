If you want to go the extra mile and add fancy text styling to your text, it's possible!

---

## Example Usage
```html
<wv>I feel woozy...</wv> No wait... I'm <sh>scared!</sh> I'm <sh m="20">REALLY SCARED!</sh> <sh m="50">AHHHHHH!</sh>
```

Stacking tags work as well.
```html
You've killed <gl c="#ff0000"><sh><cl c="#ff0000">many</cl></sh></gl>, and you still think you <gl c="#ffff00"><wv m="5" s="20" g="20"><cl c="#ffff00">deserve mercy</cl></wv></gl>?
```

## Caveats

Text encased in Fancy Text tags have a weird quirk where it will wrap according to letters instead of words. There may be some instances where you'll see the Fancy Text get broken up mid-word and won't look really great.

To fix this, manually add line breaks to the content to fix the broken text. This is a quirk of CSS not being able to transform characters that are `inline`, so the letters inside these tags are made into `inline-block` instead.

---

## Wave
```html
<wv>I feel woozy...</wv>
```
```html
<wv m="10" s="10" g="0.5">I feel woozy...</wv>
```

Make your text go up and down with waves.
- **Magnitude** (`m`): The farthest the text can go.
- **Speed** (`s`): The speed of the waves.
- **Gap** (`g`): The interval between the letters.

## Shake
```html
<sh>I'm scared!</sh>
```
```html
<sh m="10">I'm scared!</sh>
```

Make your text shake fast and quick.
- **Magnitude** (`m`): The farthest the text can go.

## Color
```html
<cl c="#ff0000">I'm red now.</cl>
```

Make your text a different color.
- **Color** (`c`): The color of the text. Can be any CSS-parsable color value (HEX code, `rgba()`, `rgb()`, etc.).

## Whirl

```html
<wh>I feel whirly...</wh>
```
```html
<wh m="10" s="10" g="0.5">I feel whirly...</wh>
```

Make your text whirl in a circle.
- **Magnitude** (`m`): The farthest the text can go.
- **Speed** (`s`): The speed of the waves.
- **Gap** (`g`): The interval between the letters.

## Glow

```html
<gl b="4" c="#ff0000">I glow red now.</gl>
```
Make your text glow.

It's highly recommended that the color be the same as the text as to how the Dialogue typing system works.
```html
<cl c="#ff0000"><gl b="4" c="#ff0000">I glow red now.</gl></cl>
```

- **Blur Amount** (`b`): The blur factor of the glow. Higher means blurrier.
- **Color** (`c`): The color of the glow. Can be any CSS-parsable color value (HEX code, `rgba()`, `rgb()`, etc.).