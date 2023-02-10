![Audio tab](https://user-images.githubusercontent.com/4536477/218083145-bd66b198-d7f2-4ddb-a555-b7cf771d5750.png)

# What can you do here?

Things to highlight in the screenshot:
* Uncategorized files will be shown in the "Not assigned" group. This are audio files that Popochiu found in the popochiu folder (res://popochiu) and you won't be able to play them with the **AudioManager**. You can assign a category with the three-vertical-dots-button.
* If you click a row in any other group, it will open the resource (.tres) file associated to it (it is an AudioCue). There you can change some properties like pitch, volume and randomization for both.

  ![dock_quick_view-audio_cue_inspector](https://user-images.githubusercontent.com/4536477/166116674-a9eb8f4e-6fab-4b65-9f48-940a768f5df8.png)

* If you change a value in any of those fields, you can use the ▶️ (play button) and the ⏹️ (stop button) in each row to test your changes and to stop the preview.
* Popochiu uses a set fo prefixes to automatically categorize the files for you: mx_ (for music), sfx_ (for sound effects), vo_ (for voices), and (ui_) for graphic interface sounds.
* New audio files will be automatically scanned if you add them while the Editor is open. But the 🔍 **Search audio files** button is there in case your files doesn't appear.