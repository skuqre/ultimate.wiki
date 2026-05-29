## Introduction
<table align="right"><tr><td>
<b>Table of Contents</b>
<ul>
<li><a href="#introduction">Introduction</a></li>
<li><a href="#example-usage">Example Usage</a></li>
<li><a href="#caveats">Caveats</a></li>
<li><a href="#wave"><code>&lt;wv&gt;</code> Wave</a></li>
<li><a href="#shake"><code>&lt;sh&gt;</code> Shake</a></li>
<li><a href="#color"><code>&lt;cl&gt;</code> Color</a></li>
<li><a href="#whirl"><code>&lt;wh&gt;</code> Whirl</a></li>
<li><a href="#glow"><code>&lt;gl&gt;</code> Glow</a></li>
<li><a href="#transform"><code>&lt;tf&gt;</code> Transform</a></li>
</ul>
</td></tr></table>
If you want to accentuate better in dialogue, certain styles of fancy text is possible. Do note that these effects do not apply in certain areas like the Log menu.
<br><br><br><br><br><br><br><br><br>

## Example Usage
```html
<wv>I feel woozy...</wv> No wait... I'm <sh>scared!</sh> I'm <sh m="20">REALLY SCARED!</sh> <sh m="50">AHHHHHH!</sh>
```
<table>
<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/265579cb-2aa6-41ef-8a04-cd086d849666" />
</td>
<td>

![zg7PBi4Zbz](https://github.com/user-attachments/assets/40b681ea-805b-4128-8a76-b0b7a213a336)

</td>
</tr>
</table>

Stacking tags work as well.
```html
You've killed <gl c="#ff0000"><sh><cl c="#ff0000">many</cl></sh></gl>, and you still think you <gl c="#ffff00"><wv m="5" s="20" g="20"><cl c="#ffff00">deserve mercy</cl></wv></gl>?
```
<table>
<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/5a2f667b-82c8-4d3d-b0db-17f40581bb3b" />
</td>
<td>

![XCI8gAPevP](https://github.com/user-attachments/assets/5fd1c5f6-b84e-466f-8149-a1e46b3ebb58)

</td>
</tr>
</table>

## Caveats

Text encased in Fancy Text tags have a weird quirk where it will wrap according to letters instead of words. There may be some instances where you'll see the Fancy Text get broken up mid-word and won't look really great.

To fix this, manually add line breaks to the content to fix the broken text. This is a quirk of CSS not being able to transform characters that are `inline`, so the letters inside these tags are made into `inline-block` instead.

<table>
<tr>
<td>

```html
It sucks when fancy words just out of nowhere <wh>break!</wh>
```
<img alt="image" src="https://github.com/user-attachments/assets/54eddaae-5989-44cf-91fb-a05ca79fd2c8" />

</td>
<td>

```html
It sucks when fancy words just out of nowhere
<wh>break!</wh>
```
<img alt="image" src="https://github.com/user-attachments/assets/91d67e21-9ecb-4713-bd60-3e5527976de8" /> 

</td>
</tr>
</table>

---

## Wave
```html
<wv>I feel woozy...</wv>
```
```html
<wv m="10" s="10" g="0.5">I feel woozy...</wv>
```
<table>
<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/61c5ec14-da3a-4202-9cc4-0dadbf617341" />
</td>
<td>

![WmPF9zM4Di](https://github.com/user-attachments/assets/8b216ad7-ff6e-4033-b44c-1eae88598905)

</td>
</tr>
</table>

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
<table>
<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/a4293c04-aea9-46e4-bdc3-e61dc6f0415b" />
</td>
<td>

![SpCKaxDvEU](https://github.com/user-attachments/assets/8c82dbbd-1009-456b-b3bd-f4064edd4239)

</td>
</tr>
</table>

Make your text shake fast and quick.
- **Magnitude** (`m`): The farthest the text can go.

## Color
```html
<cl c="#ff0000">I'm red now.</cl>
```
<table>
<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/918ee717-72ab-46b7-9cef-f9f3962f2e36" />
</td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/c51399d3-0197-49cd-b0f1-babc8e06e1a8" />
</td>
</tr>
</table>

Make your text a different color.
- **Color** (`c`): The color of the text. Can be any CSS-parsable color value (HEX code, `rgba()`, `rgb()`, etc.).

## Whirl
```html
<wh>I feel whirly...</wh>
```
```html
<wh m="10" s="10" g="0.5">I feel whirly...</wh>
```
<table>
<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/f1d07da7-e96e-469c-bdb7-9e6e88b4df12" />
</td>
<td>

![bqtSRul253](https://github.com/user-attachments/assets/9e2e7e13-1301-4c37-81da-5e8538d7d238)

</td>
</tr>
</table>

Make your text whirl in a circle.
- **Magnitude** (`m`): The farthest the text can go.
- **Speed** (`s`): The speed of the waves.
- **Gap** (`g`): The interval between the letters.

## Glow

```html
<gl x="0" y="0" b="4" c="#ff0000">I glow red now.</gl>
```
<table>
<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/d1cfded9-b6e7-404b-a9cd-54a8be692e12" />
</td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/20d4e9d2-7ed0-4d69-9709-d357661d35b8" />
</td>
</tr>
</table>

Make your text glow.

- **X Offset** (`x`): The horizontal offset of the shadow from the text.
- **Y Offset** (`y`): The vertical offset of the shadow from the text.
- **Blur Amount** (`b`): The blur factor of the glow. Higher means blurrier.
- **Color** (`c`): The color of the glow. Can be any CSS-parsable color value (HEX code, `rgba()`, `rgb()`, etc.).

## Transform

```html
<tf t="translate(90px, -30px) perspective(400px) rotateX(30deg) rotateY(-30deg) scaleX(2) scale(2)">WHAT?!</tf>
```
<table>
<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/ca86fd3d-218e-4f38-a2c5-cb2195bdee35" />
</td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/ca6c39ab-3bbe-413c-84ff-ac9f42896fba" />
</td>
</tr>
</table>

Transform your text in many different ways through CSS.

- **CSS Transform Value** (`t`): The CSS transform value, as if you're doing `transform: <value>` in CSS.

This is an **advanced** Fancy Text tag. This touches more on CSS, so there is available documentation here:

- https://www.w3schools.com/css/css3_2dtransforms.asp
- https://www.w3schools.com/css/css3_3dtransforms.asp
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transform
