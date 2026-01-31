If you want to go the extra mile and add fancy text styling to your text, it's possible!

---

## Example Usage
```html
<wv>I feel woozy...</wv> No wait... I'm <sh>scared!</sh> I'm <sh m="20">REALLY SCARED!</sh> <sh m="50">AHHHHHH!</sh>
```

![electron_Zn5ESeql1t](https://github.com/user-attachments/assets/7a0f4ed8-2659-48d5-bfff-6318ee55999d)

Stacking tags work as well.
```html
You've killed <gl c="#ff0000"><sh><cl c="#ff0000">many</cl></sh></gl>, and you still think you <gl c="#ffff00"><wv m="5" s="20" g="20"><cl c="#ffff00">deserve mercy</cl></wv></gl>?
```

![electron_QAtaPWxDN9](https://github.com/user-attachments/assets/93d8c712-bcfb-438f-a259-ef46abe0bce0)

## Caveats

Text encased in Fancy Text tags have a weird quirk where it will wrap according to letters instead of words. There may be some instances where you'll see the Fancy Text get broken up mid-word and won't look really great.

```html
It sucks when fancy words just out of nowhere <wh>break!</wh>
```
<img width="568" height="143" alt="image" src="https://github.com/user-attachments/assets/54eddaae-5989-44cf-91fb-a05ca79fd2c8" />

To fix this, manually add line breaks to the content to fix the broken text. This is a quirk of CSS not being able to transform characters that are `inline`, so the letters inside these tags are made into `inline-block` instead.

```html
It sucks when fancy words just out of nowhere
<wh>break!</wh>
```
<img width="568" height="143" alt="image" src="https://github.com/user-attachments/assets/91d67e21-9ecb-4713-bd60-3e5527976de8" />

---

## Wave
```html
<wv>I feel woozy...</wv>
```
```html
<wv m="10" s="10" g="0.5">I feel woozy...</wv>
```
![electron_3DNSIO1iF5](https://github.com/user-attachments/assets/920ba2f7-032a-4c79-bdfa-f630c4b70688)

Make your text go up and down.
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
![electron_ztkwMpSpPT](https://github.com/user-attachments/assets/b56b40b2-8ea6-4706-9e5f-e228dae6a037)

Make your text shake fast and quick.
- **Magnitude** (`m`): The farthest the text can go.

## Color
```html
<cl c="#ff0000">I'm red now.</cl>
```
<img width="425" height="60" alt="9eeQSlZqyz" src="https://github.com/user-attachments/assets/b6574f8b-4f18-4993-a2fc-7aebe3988c1d" />

Make your text a different color.
- **Color** (`c`): The color of the text. Can be any CSS-parsable color value (HEX code, `rgba()`, `rgb()`, etc.).

## Whirl
```html
<wh>I feel whirly...</wh>
```
```html
<wh m="10" s="10" g="0.5">I feel whirly...</wh>
```
![electron_LFHz96So2j](https://github.com/user-attachments/assets/8b614fa7-e9e3-49c1-841c-4b71afac1df7)

Make your text whirl in a circle.
- **Magnitude** (`m`): The farthest the text can go.
- **Speed** (`s`): The speed of the waves.
- **Gap** (`g`): The interval between the letters.

## Glow

```html
<gl b="4" c="#ff0000">I glow red now.</gl>
```
<img width="425" height="60" alt="image" src="https://github.com/user-attachments/assets/ba0a5b95-1ddf-4a43-ad53-2af4ca8c4760" />

Make your text glow.

It's highly recommended that the color be the same as the text as to how the Dialogue typing system works.
```html
<cl c="#ff0000"><gl b="4" c="#ff0000">I glow red now.</gl></cl>
```
<img width="425" height="60" alt="image" src="https://github.com/user-attachments/assets/9aa376de-22f6-4ccb-82bd-bf3adcabf17d" />

- **Blur Amount** (`b`): The blur factor of the glow. Higher means blurrier.
- **Color** (`c`): The color of the glow. Can be any CSS-parsable color value (HEX code, `rgba()`, `rgb()`, etc.).