Background music is an essential part of a Scenario.

Scrolling down the Edit Panel while having a Dialogue Entry selected, you will stumble the fields that handle audio.

## Playing BGM (Background Music)

<img width="463" height="240" alt="image" src="https://github.com/user-attachments/assets/15314345-c49a-4d09-935e-594e5309d474" />

Load a BGM through whatever way you like. Both ways will automatically embed the audio file to the Scenario and will be shareable.

> If you're wondering where to get BGM, check out the NKAS Jukebox! https://nkas.pages.dev/jukebox/
> 
> To implement within USC, press the 2nd chain icon (appears when hovering over a song) which allows you to copy the Jukebox File Link, then press "Load from URL" in USC (below the Background field) and the app will embed the audio file to your scenario.
>
> There will be cases where the link will fail to load, assuming that the BGM isn't a boss theme. If it is a boss theme, try appending `_intro` or `_loop` before the `.mp3` in the link.

When in the editor, the BGM will only play when the dialogue entry that plays the BGM is selected. When presenting the BGM will persist throughout the Scenario. This means that only one entry is required to play the BGM. When consecutive entries play the same BGM, the BGM will play repeatedly.

When BGM Fade is checked, the BGM will fade in at the duration set in seconds. The previously playing BGM will stop immediately.

## Playing SFX (Sound Effects)

<img width="463" height="190" alt="image" src="https://github.com/user-attachments/assets/5f254216-9ffc-4ab7-96ec-49e9ec419ff3" />

Like loading BGMs, load an SFX through whatever way you like. Both ways will automatically embed the audio file to the Scenario and will be shareable.

This just plays a sound without any other special caveats whatsoever.

## Playing VO (Voiceover)

<img width="463" height="190" alt="image" src="https://github.com/user-attachments/assets/ed8e3960-83f7-470f-a795-f54472de05e9" />

Like loading BGMs, load a VO through whatever way you like. Both ways will automatically embed the audio file to the Scenario and will be shareable.

Having a VO play in an entry will disable the typing sound effect. In the Logs, the entry will also include a button that can replay the VO file easily.

## Stopping Audio

<img width="463" height="182" alt="image" src="https://github.com/user-attachments/assets/209eb00b-e380-4a14-b92f-d0310851d8e7" />

**Stop BGM**, **Stop SFX**, and **Stop VO** allows you to stop leftover audio from the previous Dialogue Entry.

The number to the right of the checkbox is the duration of the fade. If you want it to stop instantly, set it to `0`.

## Other things to take note

- **Be sure to trim your sounds of silence!** Auto will only progress if all sounds have ended (with the exclusion of BGM), so if your sound has a long period of silence after the sound plays, trim it out for a smoother Auto experience!

- **Delete unused BGM, SFX, and VOs!** Unused BGM, SFX, and VOs can take up a lot of space. USC automatically embeds these audio files for ease of sharing, and when there are lots of unused audio files, sharing may be difficult. Pressing on "Delete BGM", "Delete SFX", and "Delete VO" provides you a list of the files you can delete; it **does not** delete the selected audio.