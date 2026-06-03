> [!WARNING]
> You're looking at a draft page. That's why it isn't in the sidebar yet.

## Introduction
A Collection is an archive of Scenarios that USC plays as if they were an actual Story event. When loading a Collection, USC will be in a "Collection" state where you cannot launch the editor until you exit in the Collection menu.

## Creating One
A Collection, like a Scenario, is a ZIP file that is comprised of one manifest file -- `collection.yaml`-- Scenario files, and other assets.

This `collection.yaml` file is a text file under a different extension, and this is what it should contain:
```yaml
name: "Collection Name"
author: "Your Name"
tagline: "A really cool awesome tagline."
description: |
  Description
accent_color: "#00ff86"
collection_version: "1.0"
usc_version: "1.7.0-indev"
character:
  model_path: "path/to/your/character/in/the/zip"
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
    rotate: -2.5
scenarios:
  - file: "EINKK 1-0.scn"
    prologue: true
    order: 0
  - file: "EINKK 1-1.scn"
    order: 1
  - file: "EINKK 1-0.scn"
    epilogue: true
    order: 2
  # and so on...
```