## Introduction
<table align="right"><tr><td>
<b>Table of Contents</b>
<ul>
<li><a href="#introduction">Introduction</a></li>
<li><a href="#loading-a-collection">Loading a Collection</a></li>
<li>
<a href="#creating-a-collection">Creating a Collection</a>
<ul>
<li><a href="#the-manifest">The Manifest</a></li>
<li><a href="#file-paths">File Paths</a></li>
<li><a href="#zipping">Zipping</a></li>
</ul>
</li>
<li><a href="#creating-an-advise-collection">Creating an Advise Collection</a></li>
</ul>
</td></tr></table>

Collections are archives of Scenarios that make up a whole story. It allows you to play a bunch of Scenarios as if it were an actual NIKKE Story Event. If you're looking for a way for USC to officially apply your Scenarios to a playable playlist, then Collections are exactly what you need!

<p align="center">
<img alt="Collection Menu for Secret Simulation" width="800" src="https://github.com/user-attachments/assets/121a5a89-a0a2-452b-bc4c-242850ac52c7" />
</p>

## Loading a Collection

<p align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/86f0dcad-30b7-4357-a51c-1fda393ed41e" />
</p>

You can load in a Collection by clicking the <img width="34" height="34" alt="image" src="https://github.com/user-attachments/assets/9af8a610-4360-480f-bb63-7fd268b1d008" /> Load Collection button in the Inspector Panel. Collections have the file extension `.scc`.

## Creating a Collection
Creating a Collection does not need much external programs. Collections are essentially ZIP files with specific structure, so you can make them only with Notepad and the Windows' File Explorer.

### The Manifest
This file comprises your entire Collection. This file must always be in the top-level of your Collection and must be the first thing you see when you open the Collection in a ZIP opener (like 7-Zip or WINRAR). Create a file called `collection.yaml` and open it with a text editor like Notepad. 

> [!IMPORTANT]
> Be sure that you have file extensions enabled in your File Explorer as well!
>
> https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/common-file-name-extensions-in-windows
>
> It's important, even in normal everyday usage. *Did you know this option being disabled is why the [ILOVEYOU virus](https://en.wikipedia.org/wiki/ILOVEYOU) spread?*

For an example and a template you can use, here's the `collection.yaml` file used for the Secret Simulation Collection:
```yaml
name: "Secret Simulation"
author: "skuqre"
description: |
  Einkk calls to the Commander for some help in simulating the entire Ark, needing more data to extrapolate from.

  ... and for a date, too.
accent_color: "#00ff86"
collection_version: "1.0"
usc_version: "1.7.0-indev"
character:
  model_path: "model/c928_00"
  offsets:
    x: 100
    y: -35
    scale: 0.75
logo:
  image_path: "storylogo.png"
  offsets:
    x: -350
    y: -275
    scale: 0.25
bgm:
  audio_path: "storybgm.mp3"
  audio_volume: 0.3
  audio_fade: 1.0
scenarios:
  - file: "EINKK 1-0.scn"
    prologue: true
    order: 0
  - file: "EINKK 1-1.scn"
    order: 1
  - file: "EINKK 1-2.scn"
    order: 2
  - file: "EINKK 1-3.scn"
    order: 3
  - file: "EINKK 1-4.scn"
    order: 4
  - file: "EINKK 1-5.scn"
    order: 5
  - file: "EINKK 1-6.scn"
    order: 6
  - file: "EINKK 1-7.scn"
    epilogue: true
    order: 7
```

The Manifest is a **YAML file**, meaning it is set to a specific strict format for proper parsing. Some ground rules before you write one:
- **Indentation matters**. The space before some lines matter a lot, since that defines scope in the file. Lines that are pushed with spaces (not tabs!) belong to the line above them.
<table>

<tr>
<th>Not pushed with spaces</th>
<th>Pushed with spaces</th>
</tr>

<tr>
<td width="50%">

```yaml
bgm:
audio_path: "storybgm.mp3"
audio_volume: 0.3
audio_fade: 1.0
```
**This is wrong**. `audio_path`, `audio_volume`, and `audio_fade` are separate values and is not treated as belonging to `bgm`.

</td>
<td width="50%">

```yaml
bgm:
  audio_path: "storybgm.mp3"
  audio_volume: 0.3
  audio_fade: 1.0
```
**This is the correct one**. `audio_path`, `audio_volume`, and `audio_fade` belong to `bgm`.

</td>
</tr>

<tr>
<td width="50%">

```yaml
description: |
Lorem ipsum dolor sit amet.
```
**This is wrong**. The text under `description` is not treated as actually being in `description`, as there are no spaces to define that.


```yaml
description: | Lorem ipsum dolor sit amet.
```
**This is wrong**. The text you write must be under the `description: |` line and must have 2 spaces before each line.

</td>
<td width="50%">

```yaml
description: |
  Lorem ipsum dolor sit amet.
```
**This is the correct one**. The text under `description` is treated as the actual description.

</td>
</tr>
</table>

- **Colons separate a key from its value**. `name: "Secret Simulation"` means the value of the key `name` is `Secret Simulation`.
- **Quotes encase text, always**. For consistency among text, all **single line text-like values** must be encased with double quotation marks (`"`).
  - Properties like `name`, `author`, and `accent_color`.
  - If you'd like to put double quotes in a single line text-like value, use a backslash (`\`) to put quotation marks in.
    ```yaml
    name: "\"I've Never Quoted Someone Else Before\""
    ```
    ```yaml
    name: "The \"Bestest\" Day Ever"
    ```
- **A dash (`-`) means that this is an item in a list**. For example, in the `scenarios` area, every Scenario starts with a `-` because there can be many of them.
- **A bar symbol (`|`) means that everything below the line it's in will be kept as it was written**, provided the lines have the right indentation.

You can check your `collection.yaml` files through YAML validators online like https://www.yamllint.com/.

**Top area of the file**
- `name`: The title of the Collection.
- `author`: Who made it.
- `description`: The description of the Collection. Users can read this and the above properties through the information button on the top right of the Collection Menu.
- `accent_color`: The color used to theme the Collection Menu. It can be any HTML-parseable color (HEX codes like `#00ff86`; `rgba()`, `rgb()`, etc.).
- `collection_version`: The collection version for your tracking. This is also displayed through the information button on the top right of the Collection Menu.

**Character**
```yaml
character:
  model_path: "model/c928_00"
  offsets:
    x: 100
    y: -35
    scale: 0.75
```
You can remove the entire `character` block if you don't want a character for your Collection.
- `model_path`: The path of the model relative to the location of the `collection.yaml` file. For the example above, that means there's a folder called `model` beside `collection.yaml`, and inside that folder contains at least the files `c928_00.skel`, `c928_00.atlas`, and `c928_00.png`. **The file extension is _NOT included_ in this value**.
- `offsets`: The offset of the model from the center of the Collection Menu.
  - `x`: The horizontal offset of the model.
  - `y`: The vertical offset of the model.
  - `scale`: How big the model appears. `1.0` is full size, `0.75` is 75% of the original size, `0.5` is 50% size, and so on...

**Logo**
```yaml
logo:
  image_path: "storylogo.png"
  offsets:
    x: -350
    y: -275
    scale: 0.25
```
You can remove the entire `logo` block if you don't want a logo for your Collection. But I recommend you add one anyway.
- `image_path`: The path of the logo relative to the location of the `collection.yaml` file. For the example above, that means there's an image called `storylogo.png` beside the `collection.yaml`.
- `offsets`: The offset of the logo from the center of the Collection Menu.
  - `x`: The horizontal offset of the logo.
  - `y`: The vertical offset of the logo.
  - `scale`: How big the logo appears. `1.0` is full size of the logo, `0.75` is 75% of the original size of the logo, `0.5` is 50% size of the logo, and so on...

**Background Music**
```yaml
bgm:
  audio_path: "storybgm.mp3"
  audio_volume: 0.3
  audio_fade: 1.0
```
You can remove the entire `bgm` block if you don't want background music for your Collection.
- `audio_path`: The path of the audio file relative to the location of the `collection.yaml` file. For the example above, that means there's an audio file called `storybgm.mp3` beside the `collection.yaml`.
- `audio_volume`: How loud the background music will play when the Collection Menu is open.
- `audio_fade`: How many seconds the music takes to fade in.

**Scenarios**
```yaml
scenarios:
  - file: "EINKK 1-0.scn"
    prologue: true
    order: 0
  - file: "EINKK 1-1.scn"
    order: 1
  - file: "EINKK 1-2.scn"
    title: "Overridden Title"
    order: 2
  - file: "EINKK 1-3.scn"
    epilogue: true
    order: 3
  # and so on...
```
This is the list of Scenario files that make up your Collection. It is, very much, required.

For each item in the list, these are the properties:
- `file`: The path of the Scenario file relative to the location of the `collection.yaml` file. For the example above, that means there's files called `EINKK 1-0.scn` and `EINKK 1-1.scn` beside the `collection.yaml` file.
- `order`: The number that decides where it falls in the sequence. Lower numbers play first -- USC will sort the list using this number.
- `prologue` (optional): Display this Scenario as the Prologue Scenario. It will play automatically through certain conditions.
- `epilogue` (optional): Display this Scenario as the Epilogue Scenario. Doesn't do anything right now.
- `title` (optional): Override the Scenario name from the file by providing a custom title. If this is not in the item, USC will open the Scenario file to look for the Scenario name instead.

### File paths
Every file path field in the YAML is described as "relative to the location of the collection.yaml file". The table below shows a few different ways that can play out in practice. *The examples you see are not exclusive; your file structure doesn't have to match exactly.*

<table width="100%">

<tr>
<th width="50%">YAML</th>
<th width="50%">Correct File Tree</th>
</tr>

<tr>
<td>

```yaml
scenarios:
  - file: "SCENARIO 1-0.scn"
    prologue: true
    order: 0
  - file: "SCENARIO 1-1.scn"
    order: 1
  - file: "SCENARIO 1-2.scn"
    order: 2
  - file: "SCENARIO 1-3.scn"
    epilogue: true
    order: 3
```

</td>
<td>

```
collection-folder/
├── collection.yaml
├── SCENARIO 1-0.scn
├── SCENARIO 1-1.scn
├── SCENARIO 1-2.scn
└── SCENARIO 1-3.scn
```

</td>
</tr>

<tr>
<td>

```yaml
scenarios:
  - file: "scenarios/SCENARIO 1-0.scn"
    prologue: true
    order: 0
  - file: "scenarios/SCENARIO 1-1.scn"
    order: 1
  - file: "scenarios/SCENARIO 1-2.scn"
    epilogue: true
    order: 2
```

</td>
<td>

```
collection-folder/
├── collection.yaml
└── scenarios/
    ├── SCENARIO 1-0.scn
    ├── SCENARIO 1-1.scn
    └── SCENARIO 1-2.scn
```

</td>
</tr>

<tr>
<td>

```yaml
character:
  model_path: "model/c928_00"
  offsets:
    x: 100
    y: -35
    scale: 0.75
```
**Remember: the file extension is _not included_ for `model_path`.**
</td>
<td>

```
collection-folder/
├── collection.yaml
└── model/
    ├── c928_00.atlas
    ├── c928_00.skel
    └── c928_00.png
```

</td>
</tr>

<tr>
<td>

```yaml
logo:
  image_path: "assets/storylogo.png"
  offsets:
    x: -350
    y: -275
    scale: 0.25
bgm:
  audio_path: "assets/storybgm.mp3"
  audio_volume: 0.3
  audio_fade: 1.0
scenarios:
  - file: "scenarios/SCENARIO 1-0.scn"
    prologue: true
    order: 0
  - file: "scenarios/SCENARIO 1-1.scn"
    order: 1
  - file: "scenarios/SCENARIO 1-2.scn"
    epilogue: true
    order: 2
```

</td>
<td>

```
collection-folder/
├── collection.yaml
├── assets/
|   ├── storybgm.mp3
|   └── storylogo.png
└── scenarios/
    ├── SCENARIO 1-0.scn
    ├── SCENARIO 1-1.scn
    └── SCENARIO 1-2.scn
```

</td>
</tr>

<tr>
<td>

```yaml
logo:
  image_path: "assets/image/storylogo.png"
  offsets:
    x: -350
    y: -275
    scale: 0.25
bgm:
  audio_path: "assets/audio/storybgm.mp3"
  audio_volume: 0.3
  audio_fade: 1.0
scenarios:
  - file: "scenarios/SCENARIO 1-0.scn"
    prologue: true
    order: 0
  - file: "scenarios/SCENARIO 1-1.scn"
    order: 1
  - file: "scenarios/SCENARIO 1-2.scn"
    epilogue: true
    order: 2
```

If you like organizing your files to a tea, you can go deeper than one sub-folder in.

</td>
<td>

```
collection-folder/
├── collection.yaml
├── assets/
|   ├── audio/
|   |   └── storybgm.mp3
|   └── image/
|       └── storylogo.png
└── scenarios/
    ├── SCENARIO 1-0.scn
    ├── SCENARIO 1-1.scn
    └── SCENARIO 1-2.scn
```

</td>
</tr>

</table>

You can organize your files in however way you see fit (except for `collection.yaml`, don't put it in a sub-folder), but everything must live inside **one shared folder** (no files outside your collection folder), and the file paths in your YAML **must correctly reflect wherever you placed them**.

### Zipping
To create a Collection file, you must zip all your files to a `.zip`. The `collection.yaml` file **must sit at the very top level of the ZIP file**, not buried inside a sub-folder.

When you open the ZIP file (before turning it into a Collection file), you must see the files you zipped like this:
```
collection.zip
├── collection.yaml <--- at the very top, just below the ZIP file itself in the hierarchy
├── storylogo.png
└── scenarios/
    ├── SCENARIO 1-0.scn
    ├── SCENARIO 1-1.scn
    └── SCENARIO 1-2.scn
```

If you open the ZIP file and you have to open another folder to get to the `collection.yaml` file, then that ZIP file is erroneous and you need to try zipping the files again.

<table>

<tr>
<td>Select all the files in your Collection folder.</td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/b240eb85-db7c-4f63-964f-050bfa7791e2" />
</td>
</tr>

<tr>
<td>

Right click a selected file, and move your mouse to **Send to**, then click **Compressed (zipped) folder**.

</td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/945dc466-ca05-4f99-8bd6-fa892c40339d" />
</td>
</tr>

<tr>
<td colspan="2" align="center">

For double checking, you can open the ZIP file (double click, not extract), and if the phrase:

*"If you open the ZIP file and you have to open another folder to get to the `collection.yaml` file, then that ZIP file is erroneous and you need to try zipping the files again."*

does **not** apply to you, then you're good to go.

</td>
</tr>

<tr>
<td>

Rename the ZIP file to whatever name you want, then replace the `.zip` with `.scc`. You will be prompted about "If you change a file name extension, it may become unusable." -- ignore that since USC will be able to use the file. 

</td>
<td align="center">

Rename

<img alt="image" src="https://github.com/user-attachments/assets/6a76018e-fb09-4762-9107-96f419cd1fe6" />

to

<img alt="image" src="https://github.com/user-attachments/assets/57727763-1ff0-455f-bf0d-d97e745bdf26" />


</td>
</tr>

</table>

And hey presto! There's your Collection!

## Creating an Advise Collection

An Advise Collection is a Collection made to feel like an actual Advise session. It turns USC into the Advise interface, where clicking on "Advise" will pick a random (untouched) Scenario from the `scenarios` list.

<img alt="image" src="https://github.com/user-attachments/assets/60e60627-4211-43b8-9647-ab5800fb58ec" />

<br>

For a templace, you can use the YAML from the Advising Einkk Collection below.
<details>
<summary>Click to see YAML</summary>

```yaml
name: "Advising Einkk"
author: "skuqre"
description: |
  Einkk asks you life's biggest questions.
accent_color: "#00ff86"
collection_version: "1.0"
usc_version: "1.7.3-indev"
advise:
  character_name: "Einkk"
  rank:
    min: 1
    max: 40
character:
  model_path: "model/c928_00"
  offsets:
    x: 0
    y: 150
    scale: 0.75
bgm:
  audio_path: "advisebgm.mp3"
  audio_volume: 0.3
  audio_fade: 0.5
scenarios:
  - file: "ADVISE 01.scn"
    order: 0
    correct_answer:
      entry_index: 3
      choice_index: 0
  - file: "ADVISE 02.scn"
    order: 1
    correct_answer:
      entry_index: 3
      choice_index: 0
  - file: "ADVISE 03.scn"
    order: 2
    correct_answer:
      entry_index: 3
      choice_index: 0
  - file: "ADVISE 04.scn"
    order: 3
    correct_answer:
      entry_index: 2
      choice_index: 0
  - file: "ADVISE 05.scn"
    order: 4
    correct_answer:
      entry_index: 3
      choice_index: 0
  - file: "ADVISE 06.scn"
    order: 5
    correct_answer:
      entry_index: 3
      choice_index: 0
  - file: "ADVISE 07.scn"
    order: 6
    correct_answer:
      entry_index: 6
      choice_index: -1
  - file: "ADVISE 08.scn"
    order: 7
    correct_answer:
      entry_index: 3
      choice_index: 0
  - file: "ADVISE 09.scn"
    order: 8
    correct_answer:
      entry_index: 5
      choice_index: 0
  - file: "ADVISE 10.scn"
    order: 9
    correct_answer:
      entry_index: 3
      choice_index: 0
  - file: "ADVISE 11.scn"
    order: 10
    correct_answer:
      entry_index: 3
      choice_index: 1
  - file: "ADVISE 12.scn"
    order: 11
    correct_answer:
      entry_index: 4
      choice_index: 1
  - file: "ADVISE 13.scn"
    order: 12
    correct_answer:
      entry_index: 3
      choice_index: 1
  - file: "ADVISE 14.scn"
    order: 13
    correct_answer:
      entry_index: 3
      choice_index: -1
  - file: "ADVISE 15.scn"
    order: 14
    correct_answer:
      entry_index: 3
      choice_index: 1
  - file: "ADVISE 16.scn"
    order: 15
    correct_answer:
      entry_index: 3
      choice_index: 1
  - file: "ADVISE 17.scn"
    order: 16
    correct_answer:
      entry_index: 4
      choice_index: 1
  - file: "ADVISE 18.scn"
    order: 17
    correct_answer:
      entry_index: 2
      choice_index: 1
  - file: "ADVISE 19.scn"
    order: 18
    correct_answer:
      entry_index: 9
      choice_index: 1
  - file: "ADVISE 20.scn"
    order: 19
    correct_answer:
      entry_index: 2
      choice_index: 1
```

</details>

**Advise**
```yaml
advise:
  character_name: "Einkk"
  rank:
    min: 1
    max: 40
```
This block is needed to turn the Collection to an Advise Collection.
- `character_name`: The character that we're advising. This directly modifies the gray text under the "RANK" text that displays the name.
- `rank`: The rank system this Advise will use. The progress for the Rank is calculated by the touched Advises vs the total Advises.
  - `min`: The minimum rank, should be 1 for most cases.
  - `max`: The maximum rank. Can be anything.

**Correct Answer (Scenario file)**
```yaml
  - file: "ADVISE 20.scn"
    order: 19
    correct_answer:
      entry_index: 2
      choice_index: 1
```
In an item in the Scenarios list, you need to include this small `correct_answer` block to make USC know which one is the correct answer.
- `correct_answer`: Sets a correct answer to a Choice-type entry.
  - `entry_index`: The zero-based index of the Choice-type Dialogue Entry USC has to track.
  - `choice_index`: The zero-based index of the choice in the Choice-type entry.

<table>
<tr>
<td><img alt="image" src="https://github.com/user-attachments/assets/04384c79-371b-4d41-9e4c-03d8d017db29" /></td>
<td>

Let's say you have a set up like this.

To find `entry_index`, count from the top of the Dialogue Entry list, starting from zero.
- `0`: "Entry 0"
- `1`: "Entry 1"
- `2`: "Entry 2"
- `3`: "Choice 0, Choice 1"

The Choice-type entry is at index `3`, so our `entry_index` is `3`.

</td>
</tr>

<tr>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/d0921e79-242c-49ea-b98b-6ae2c0c997fe" />
</td>
<td>

Now, let's look for `choice_index`.

Same philosophy for `entry_index`, where you count from the top of the Choice list, starting from zero.
- `0`: "Choice 0"
- `1`: "Choice 1"

Now, it'll be up to you which one of the two is the right answer.

If you're doing a Paradox question where there is no right answer, you can put in:
- `-1`: "Both answers are correct"
- `-2`: "Both answers are wrong"

This little block will define whether a `120` or a `100` notification will show up when the Advise Scenario is opened through the Advise Collection Menu.

</td>

</tr>

</table>

If you'd like to learn more on creating an Advise Scenario with multiple branches, it is recommended to look into [Dialogue Jumping](/skuqre/ultimate/wiki/Dialogue-%E2%80%90-Jumping/), the key concept that makes Advise Scenarios possible.