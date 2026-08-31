## Introduction
When doing Character Fades, there must be some considerations. Character Fades do a dithering fade effect to characters to appear or disappear similar to the one in-game, however much more low quality.

## Character Fades

<img align="right" alt="image" src="https://github.com/user-attachments/assets/86909a4a-2113-42f0-95ba-28cda971edf3" />
Character Fades can be set through the Character Fade list. To make a character fade in or out, click on "Add character to fade" and it'll create a new slot for you to change. The first item in the list of the example image to the right is a "slot", and you can add more than one. 
<br><br>
Here's what they are from left to right:
<ul>
<li><code>Character</code>: The Character to fade. When <code>None</code>, no characters will be faded.</li>
<li><code>Duration</code>: How long the fading takes. The longer it is, the choppier the dither fade animation will be.</li>
<li><code>Delay</code>: How long until the fading happens from progressing to the Entry.</li>
<li><code>Direction</code>: The direction in which the Character will fade.</li>
<ul>
  <li><b>In</b>: The character goes from invisible to visible.</li>
  <li><b>Out</b>: The character goes from visible to invisible.</li>
</ul>
</ul>

## Very Important Caveat
When doing Character Fades, there must be a default state this character has at the **_first_ Dialogue Entry**. That means, you have to put a slot for your Character in the first Dialogue Entry and set their default "fade" state there.

If the Character is appearing later, add a slot to the Character Fade list of the first Dialogue Entry and set the Character to your character, set it to 0 duration with a direction of out. You'll be making this Character enter through a different entry using the **In** direction further down the line in a different entry.




