A sprite consists of these:
* Images
* Animations
  * Frames (index, duration, image index)
* Variables

Note: An image too big can crush the game. Try to keep them contained within the screen.

## Opening a Sprite on the editor

All the sprites used in the game are located under `data_lt2/ani` and end in `.arc` or `.arj`. When selecting a sprite on the filesystem, a page will open next to the filesystem showing the different images contained in the sprite, with a slider to select the image to see. On the top bar a menu named `Sprite` will appear, with just one option: `Edit Sprite`.

![sprite_fs](https://user-images.githubusercontent.com/29832564/170534730-ea09cb9d-f010-40f3-9b86-7acfef779093.png)

When clicking on `Edit Sprite`, a new tab will open on the editor for the selected sprite.

## Sprite Editor

After opening the Sprite Editor, it should look something like this (the red squares mark the different parts of the sprite editor).

![sprite_editor_images](https://user-images.githubusercontent.com/29832564/170535542-18587674-219a-4f03-bbaf-9fb0433d29ae.png)

The editor is divided into different sections:
* The top left list are all the animations contained on the sprite.
* The center left image and slider correspond to the animation selected on the list. The slider selects the current frame and shows the image which corresponds to that frame.
* The bottom left values correspond to the current frame.
  * The first value has an unknown function, it should be left as is.
  * The second value is the duration of the frame in frames (1 frame = 1/60th of a second).
  * The last value corresponds to the image index.
* The right has two tabs: one for images and one for variables.

The sprite menu at the top left shows the different options for editing the sprite:

![sprite_menu](https://user-images.githubusercontent.com/29832564/170537031-f03e58a5-9298-4cfb-9c0e-b8c1b52c9b23.png)

All options are self explanatory.
