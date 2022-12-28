Places contain different objects with diferent functions:
- Hintcoins, which you can pick up and exchange for hints on puzzles.
- Sprites, which serve to bring the otherwise static background to life. You cannot interact with these.
- Objects, which are sprites you can interact with by clicking them.
- Comments, which are zones layton and luke comment on when clicked.
- Exits, which lead you to other places.

They also have some properties which affect how the place functions.

## Opening a Place in the editor

Each place can have a variety of versions depending on the progression of the player. How this progression is handles is still not fully known, so there's no way to edit that progression.

Anyway, you can find all place's versions by unfolding it.

![[images/place-list.png]]

When clicking on a version, the previewer will show the place with all objects and sprites.

![[images/place-open.png]]

The previewer also has an overlay, which shows the objects as green rectangles, the comment zones as blue rectangles, and the hintcoins as yellow rectangles. This overlay can be turned on or off using the button at the top left corner.

![[images/place-overlay-disable.png]]

Disabling the overlay shows how the place would show in game.

On the editor, you'll find 6 tabs for all the place's data, together with *Preview* and *Save* buttons.

![[images/place-properties.png]]

On the properties tab you'll find:
- The index of the place.
- The position of Layton on the map on the top screen.
- The index of the background image. Corresponds to the background `map/main<id>`.
- The map image index for the top image. Corresponds to the background `map/map<id>`.
- The background music index, although it's still unkown how this field fully operates.

![[images/place-hintcoins.png]]

On the hintcoin tab, you'll see 4 values for each hintcoin, a position and a size.

![[images/place-sprites.png]]

On the sprites tab, you'll see two values for the position of the sprite and one for the name of the filename. If you ignore the extension, which always has to be `.spr`, the sprite corresponds to `bgani/<filename>`. It will play its `gfx` animation.

![[images/place-objects.png]]

On the objects tab, there are first 4 values for position and size. This size has nothing to do with the size of the sprite, but rather is the area the player can press to interact with the object.

The next value is a Character Index, which determines which sprites is used for the character. The sprite used is `eventobj/obj_<id>`, playing its `gfx` animation.

After that we have an Event Index, which is the event to start when interacting with the object, and after that we have an unknown field, the purpose of which we still don't know.

![[images/place-comments.png]]

On the comments tab, there are first 4 values for position and size. Afterwards, there is the character index of the character which says the comment (0 - Layton, 1 - Luke).

Then, there is the index of the comment text, which corresponds to the text `place/en/tobj.plz/tobj<id>`.

![[images/place-exits.png]]

On the exits, first we have 4 values representing the position and size of the exit. Then we have an image index, corresponding to the sprite `map/exit_<id>`.

Then we have values unk0-1, which we are not entirely sure how they behave. We know one might affect whether the last value is an event or a place index (possible unk1), but we aren't sure yet.

After, we have the next map X and next map Y values. For instance, in the image above, 133 is the same as place 14's Map X and 111 is the same as its Map Y. This value seems to be ignored by the game unless the top map is being changed (different map index between places).

Last, we have an event or place index, which will be set as the next event or place.