EventScript is a language created for people who don't know coding to be able to write events.

An EventScript is divided into two sections.
* A setup section (starts with `-- setup --`) where the top and bottom images are set and where the characters are initialized.
* A script section (starts with `-- script --`) where a list of events specifies how an event should play.

Note: when a command syntax is written, you have to replace the uppercase parts with the data you want.

# Setup section

## Setting top/bottom image

To set the top or bottom image you have to use the `set` command. Its syntax is `set ["top image" or "bottom image"] ID`. The image id corresponds to `data_lt2/bg/event/sub<id>.arc` for the top image and to `data_lt2/bg/map/main<id>.arc` for the bottom image.

For example:  
`set "top image" 0` would set the top image to `data_lt2/bg/event/sub0.arc`.

## Initializing characters

To initialize a character you have to use the `character` command. Its syntax is `character NAME with id ID slot SLOT animation ANIMATION_ID [is or isn't] visible`.

For example:  
`character Layton with id 0 slot 0 animation 1 is visible` would create a character named `Layton` with character id 0, at slot 0 (on the left), animation number 1, and visible from the start.

Note: To see animation id's use the sprite editor selecting the sprite `data_lt2/ani/eventchr/chr<character_id>.arc`. You can find a list of characters and their corresponding ids at the [Event Character IDs Appendix](https://github.com/thatrandomstranger/LaytonEditor/wiki/Editing-Events-(DCC)#event-characters-appendix).

## Example Setup Section

```
-- setup --
set "top image" 0
set "bottom image" 1
character Layton with id 1 slot 0 animation 1 isn't visible
character Luke with id 2 slot 2 animation 1 isn't visible
character Schrader with id 3 slot 0 animation 1 isn't visible
```

# Script section

## Fading the screen

To fade the screen use the `fade` command. Its syntax is `fade [in or out] [top, bottom/btm or both]`.

For example:  
`fade in top` would fade in the top screen.

You can also specify how long the fade should last by writing the command as `fade [in or out] [top, bottom(btm) or both] in VALUE [frames or seconds]`.

For example:  
`fade out both in 10 frames` would fade out both screens in 10 frames.  
`fade in btm in 6 seconds` would fade in the bottom screen in 6 seconds.

Note: 60 frames = 1 second.

## Loading a background

To load a background on a screen use the `load` command. Its syntax is `load [top or bottom/btm] PATH_BG`. The path is relative to `data_lt2/bg`. It is recommended for paths to end in `.bgx` rather than `.arc` (they will correspond to the `.arc` file anyway). If a `?` sign is present on the path, it will be replaced with the current rom language. For example, `ebg/?/ebg_29.bgx` will correspond to `ebg/en/ebg_29.bgx`. This way you can create scripts compatible with multiple languages.

For example:  
`load bottom ebg/ebg_1.bgx` would load `data_lt2/bg/ebg/ebg_1.arc` to the bottom screen.