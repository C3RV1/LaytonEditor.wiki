A sprite consists of:
* A list of images which can be used as animation frames.
* A list of animations (each with a name and other data).
  * Each animation has a list of frames, which is the images that it should play.
* A list of variables, used to draw the sprite at an offset or at a certain position, for example.

Note: An image too big can crush the game. Try to keep them contained within the screen.

## Opening a Sprite on the editor

Opening a sprite on the editor can be achieved by clicking any file under the Sprites category. When the sprite is opened, you'll see three tabs on the right editor:
- The [[Sprites#Images tab|Images tab]].
- The [[Sprites#Animations tab|Animations tab]].
- The [[Sprites#Variables tab|Variables tab]].

![[images/sprite-open.png]]

After doing any modifications on the file, click the **Save** button at the bottom.

## Images tab

This tab can be used to edit the images present on the file. By clicking any of the images, you can preview it on the editor.

![[images/sprite-image-preview.png]]

Right clicking on any image will bring up a context menu allowing to import from and export to PNG, remove the image, or append an image at the end.

![[images/sprite-image-context-menu.png]]

Clicking `Append PNG at the end`, `Import PNG` or `Export PNG` will bring up a file dialog for PNG files.

Appending an image at the end can also be used without having selected any image.

![[images/sprite-image-context-menu2.png]]

After importing a PNG at the end, you'll see it added to the list of images.

![[images/sprite-image-append.png]]

Images can be reordered by dragging and dropping them on the list.

![[images/sprite-image-reorder.png]]

Note: even when frames are reordered, animations will stay the same. This means that if an animation frame points to the first image and you reorder it, the animation frame will still point to the same image.

## Animations tab

When opening this tab, you'll see a list of all the animations present on the file.

![[images/sprite-animations-list.png]]

This list can be reordered by dragging and dropping animations, and animations can be renamed by double clicking them.

![[images/sprite-animations-rename.png]]

Right clicking on an animation will allow to remove it or append another animation at the end.

When clicking on an animation, a list of frames will appear underneath. The frames can be reordered by dragging and dropping them within the list. Right clicking a frame will allow to remove it or append another one at the end.

![[images/sprite-animations-frames.png]]

Each frame has an associated image and a duration in frames (the game runs at 60 frames, so 60 frames = 1 second). This information can be modified after clicking on a certain frame.

![[images/sprite-animations-frame-edit.png]]

Modifying the *Image index* attribute selects the image from the Images tab to use in this frame. The index starts from 0, being 0 the first image on the file. Modifying the *Duration* attribute sets the frame duration in frames.

There's another tab when editing an animation titled **Properties**. This tab manages the properties of this particular animation.

![[images/sprite-animations-properties.png]]

This tab has 4 options:
- The child X and Y offsets. If this values are 20 and 10 respectively, the child image will be 20 pixels left and 10 pixels down from the position of this image.
- The child animation index. It's an index starting from 0 representing the animation the child should play.
- A frame order attribute, which has 3 different modes:
	- Looping. When the animation finished playing, it will start again from the beginning.
	- No Looping. When the animation finished playing, it will stay at the last frame.
	- Custom. This option enables another option when editing a frame named "Next Index". It represents the frame which will play after the current frame.

![[images/sprite-animations-custom-order.png]]

![[images/sprite-animations-next-index.png]]

For example, the Next Index on the image above repersents that after playing frame 0 it should play frame 1, as labeled on the frame list.

**Note: we recommend sticking to the `Looping` and `No Looping` options.**

## Variables tab

This tab is used to modify the child image of the file and the variables it uses.

![[images/sprite-variables.png]]

By double clicking any value on the table, you can modify it (a part from the `child_image` variable name). Some variables used are:
- `pos` to represent the position of the image as Value0 and Value1 in pixels.
- `drawoff` to represent the offset the image should be drawn from its position set by code.

Not all image possibilites are known and we don't quite know how they work. For now, we recommend sticking to modifying the variables.

The child image is always located under the `sub` folder, and should end in the `.ani` extension.

![[images/sprite-child-images-folder.png]]

For example, the selected image would be child image `chr10_face.ani`.