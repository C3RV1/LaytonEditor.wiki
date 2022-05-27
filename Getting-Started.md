## The Interface

Upon opening LaytonEditor, you'll be greeted by two windows. One of these is a previewer, used to test events, rooms, puzzles... The other one is the main editor from where you can open the rom, view the files, and perform any edits.

![both_windows](https://user-images.githubusercontent.com/29832564/170525747-bf7b8539-779c-4784-a835-4adb24cb3a14.png)

The instructions on the editor window indicate how to open a ROM.

## Filesystem

Once the ROM has been opened, a tab will be opened in the editor named "Rom FS". In this tab you will be able to see the tree structure of the ROM.

![filesystem](https://user-images.githubusercontent.com/29832564/170526364-2e65e1b4-29c9-4d6f-a106-476c4ced8b2f.png)

The filesystem will have its own menu at the top. The different options are self explanatory.

![filesystem_options](https://user-images.githubusercontent.com/29832564/170686774-fe3e6802-dd1f-419b-924a-d0080c8b1c5b.png)

When exploring the file structure, certain file types will be previewed in the editor. When this happens, a new option might appear at the top which gives specific actions for this filetype.  
Example opening a music file:

![sound](https://user-images.githubusercontent.com/29832564/170526985-b346266a-e811-49c3-92a4-1fe1728acfc0.png)

## List of folders and their uses
* `data_lt2/ani`: Contains animated sprites.
* `data_lt2/bg`: Contains background images.
* `data_lt2/chara`: Unknown for now.
* `data_lt2/decuma`: Handwriting recognition, shouldn't be modified.
* `data_lt2/event`: Contains all the events inside archives.
* `data_lt2/event/<lang>`: Contains the text for the dialogues. Shouldn't be modified directly as the event editor automatically modifies it.
* `data_lt2/font`: Contains fonts.
* `data_lt2/movie`: Contains movie files.
* `data_lt2/nazo/<lang>`: Contains puzzle data.
* `data_lt2/place`: Contains room data.
* `data_lt2/rc`: Unknown for now.
* `data_lt2/script`: Various scripts. Usually don't need to be modified.
* `data_lt2/sound`: Contains all sequenced music, sound effects, samples and presets.
* `data_lt2/stream`: Contains all streamed music and sound effects.
* `data_lt2/txt`: Various texts seen in game.
