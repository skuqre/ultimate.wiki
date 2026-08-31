## Introduction
In USC, you can move the camera in two major ways:
1. Focusing
2. Triggers

Here's what they are and which one to use when.

## Focusing

<img align="right" alt="image" src="https://github.com/user-attachments/assets/ea155d9c-20e9-4a43-b178-0f111053808d" />
Focusing is located in the Edit Panel while having a Dialogue Entry selected. This allows you to easily create pans without messing with triggers. Simply tick the checkboxes next to the numbers and change them as you see fit. The viewport will move to the location proper once they're updated and ticked.
<br><br>
Also, when the camera toggle in the viewport is active and you move the camera through the viewport, the currently selected Dialogue Entry's focus values will change to the cameras position, making it focus to the position you moved the camera to. This is an easy way to create freehand pans.
<br><br>
This is used when making simple pans to characters that speak in the Entry.
<br><br><br><br><br><br><br>

## Triggers

<img align="right" alt="image" src="https://github.com/user-attachments/assets/ea4937f5-d262-4713-a7dd-8394cedd921d" />
Moving the camera through triggers is done using the <code>Camera: Move</code> trigger, while zooming the camera is done through the <code>Camera: Zoom</code> trigger. This allows for finer control when moving the camera, like adding a delay before the camera moves, unlike Focusing.
<br><br>
The example image to the right will move the camera for 1 second after 3 seconds has passed.