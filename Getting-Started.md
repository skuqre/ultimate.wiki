How does the basic flow of making a Scenario go?

Well, if you have a story in mind, you can get started immediately.

## Adding Characters
The panel at the top left is the Character Panel. This panel lists the characters in the Scenario.

Press the "+" button beside the Character header to add a new Character.

<img width="480" height="65" alt="image" src="https://github.com/user-attachments/assets/bcb487ca-b486-4ca1-86bc-e777c0fdca0a" />

It will open up a menu that gives you two choices: **Look through NKAS**, or **Locally loaded files**.
- **Look through NKAS** will allow you to search through the [NKAS viewer](https://nkas.pages.dev/viewer/)'s available models and add them straight into the Scenario. Just search for the character you want, then press the "+" button beside them.
  - A caveat of this is that an **internet connection is required to load in your scenario**.
- **Locally loaded files** will allow you to load your own Spine models and add them to your Scenario. 
  - When sharing your scenario to others, **they also need to load in your custom spine models**.
<details>
<summary><b>If you're going through "Locally loaded files", click me because this requires some additional steps.</b></summary>
<ol>
<li>Click on "Load new model."</li>
<li>
Select the three or more files that comprise your custom Spine model.<br>
<b>These must be named the same, and must have the following</b>:
<ul>
<li>One <code>.skel</code> file</li>
<li>One <code>.atlas</code> file</li>
<li>At least one <code>.png</code>; or all of the <code>.png</code> files mentioned in the <code>.atlas</code> file</li>
</ul>
</li>
<li>Once the model loads in, it will take the name of your file as the name. You can press on the "+" button to add your custom model in.</li>
</ol>
If you'd like to change the name of your model after loading it in, click on "Open Folder" next time you press "Locally loaded files" and rename the folder. You may need to refresh the list with the button to the right of the search bar.
</details>

Once you see your character in the little viewport on the top right, you've loaded in your character properly. Next is we want to position them right.

Select your character by clicking on it in the Character Panel. When it has a green border, that means it's selected. The Inspector Panel to the right of the Character Panel will update as well.

While having a character selected, the Inspector Panel will allow you to change the character's initial position, scale, rotate, and opacity. Modify these values until you feel they look right.

<img width="463" height="271" alt="image" src="https://github.com/user-attachments/assets/f7282bf8-15e3-4c6d-8548-4fa8ac5ee1ca" />

There are composition guides available if you need help in positioning the character. The toggles for them are located on the top left of the viewport.

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/941ba493-98d3-4d46-80df-f2e1edacb2db" />

If you've now finished changing them to your liking, we can now move on and add dialogue for them to speak.


<details>
<summary><b>Did you load a custom model that has a talking animation?</b></summary>
<p>
If your custom model <b>does not</b> have the animations <code>talk_start</code> and <code>talk_end</code>, it is <b>highly recommended</b> you set the correct animations through the "Talk Start Animation" and "Talk End Animation" drop-downs.
</p>
<img width="464" height="171" alt="image" src="https://github.com/user-attachments/assets/2546bd62-3b2a-4786-8ef2-4dc18329b0e9" />
</details>

## Adding Dialogue
The panel at the bottom left is the Dialogue Panel. This panel lists the Dialogue Entries in the Scenario.

Press the "+" button beside the Dialogue header to add a new Dialogue Entry.

The Edit Panel to the right of the Dialogue Panel will update with a drop-down that says "Type."<br>
There are many different types. Typically, "Speech" is the most used type for characters to speak, but I'll list what each of them do here.

| Type | Description |
| ---- | ----------- |
| Speech | Used for when **characters** speak. This is the most commonly used type. |
| Choice | Used for when **you / the reader** speaks. In game, this is the Commander's dialogue. |
| Narration | Used for when an **omnipresent being** describes what is happening. |
| Monologue | Used for someone's **inner thoughts**. In game, this is commonly used when the Commander thinks to himself or when a character speaks to themself. |
| Blabla Message | Used for when characters send a message in Blabla (the messenger app). Similar to "Speech" but in Blabla. |
| Blabla Choice | Used for when **you / the reader** sends a message in Blabla. Similar to "Choice" but in Blabla. |
| Blabla Thought | Used for when either an **omnipresent being** or **you / the reader** describes what is happening. |

For simplicity, let's pick "Speech" for now.

Going down, there'll be a sleuth of new fields to use, but let's look at the most basic stuff for now.

### Character

<img width="465" height="378" alt="image" src="https://github.com/user-attachments/assets/1eaa6bf7-87ec-4364-b01d-6b6579816e75" />

This part is where most stuff with Characters are handled.
- **Character**: This allows you to select the character that will speak. Select the character you just added so that they can do their talking animations (`talk_start` and `talk_end`) while the dialogue types in.
- **Expression**: What the character you selected's expression will be when the dialogue types in. "Match initial expression" allows you to quickly set it to the initial animation from the Inspector Panel.
- **Play Animation**: If you want the character to play an animation when the dialogue types in. This is most commonly used when a character does their tap animation in a Scenario.
- **Loop Animation**: If you want the animation in Play Animation to loop.

### Dialogue

<img width="465" height="214" alt="image" src="https://github.com/user-attachments/assets/059ea701-6f0b-46df-9616-6160961f1b8a" />

This part is where the actual Dialogue stuff is in.
- **Name**: Who says this dialogue?
- **Content**: What is being said in this dialogue?

Just write what you want in both of these fields, and then it'll be all gravy.

<img style="max-width: 100%; aspect-ratio: 16 / 9;" alt="image" src="https://github.com/user-attachments/assets/39157942-dd8b-474a-a170-c21815228cc3" />

**Now you've added a character and a dialogue entry to the Scenario!**

### Playing the Scenario

<img alt="image" src="https://github.com/user-attachments/assets/ef48149e-1f51-473d-89a1-c5488091a255" />

Just press this button on the bottom left of the viewport to view the scenario as if it's in the game.

<img style="max-width: 100%; aspect-ratio: 16 / 9;" alt="image" src="https://github.com/user-attachments/assets/a645c7a2-558a-44b2-8045-7a0cd0fb766d" />

### Saving and Loading Scenarios

To save Scenarios, press this button in the Inspector Panel. The keybind `CTRL` + `S` works as well.

<img width="481" height="65" alt="image" src="https://github.com/user-attachments/assets/e27fd224-9770-4b8e-8f3c-3f11809f153c" />

To load Scenarios, press this button in the Inspector Panel. The keybind for this is `CTRL` + `O`.

<img width="481" height="65" alt="image" src="https://github.com/user-attachments/assets/6332ac56-894f-4ff8-a0c7-39db26d13aed" />

### (EXTRA) Adding Color to the Dialogue

You may have noticed that the strip beside the character's name in the viewport is not colored to the Character.

Common behavior in the game is that most NPCs have this colored to white and playable characters have it colored to their theming. *But what if you want the NPC to have a colored strip?*

A button in the Character Panel's header allows you to define what names have what color. Click the palette button.

<img width="480" height="65" alt="image" src="https://github.com/user-attachments/assets/e4dc51cd-0ddc-4f08-8790-50bd4ef596ad" />

This opens up the Color Definitions menu.

<img width="468" height="436" alt="image" src="https://github.com/user-attachments/assets/fd39836e-276a-4cd4-9e95-c4d5adbbb20f" />

Let's add a new definition by clicking on "Add new definition."

<img width="468" height="436" alt="image" src="https://github.com/user-attachments/assets/880761b6-e635-475a-84f6-4351c158e466" />

You can change the part with "New Color Definition" to the name of the character you want to have a colored strip. I have Einkk in my list, so I'll change it to Einkk.

The white square beside it is the actual color. Clicking on it will open up a color picker. I have my own color for Einkk (`#c2cfa1`), so I'll be setting mine to that.

<img width="468" height="436" alt="image" src="https://github.com/user-attachments/assets/3723b4e1-e934-4118-a3af-192bdc88f8e2" />

Press "Save" to save your changes.

... and done! You can notice that some parts of the interface change to the color you've set, assuming the names are the same. But, now that you have defined a color for that name, the color strip beside the character name have changed colors.