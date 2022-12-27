An event is a sequence in which characters talk to each other, and are the main way to show story in a Layton2 game.

Each event is represented with an id consiting of 5 numbers (ex. 10030). It also has the following information:
- A top and bottom image id.
- Up to 8 characters (character id, slot, animation, visibility).
- Commands which play in sequence.

## Opening an Event on the editor

When unfolding the event category, a list of the event groups will be presented. Each event group groups the events according to the first to digits of its id, as to not clutter the editor.

![[images/event-top-list.png]]

When opening an event group, all of its child events will be listed.

![[images/event-unfolded-list.png]]

When clicking on an event, the previewer will start playing that event and the right panel of the editor will allow modifying the information contained on that event.

![[images/event-open.png]]

The right panel has two tabs when editing an editor: a **Properties** tab and a **Script** tab. The **Properties** tab allows editing the top image, the bottom image and the characters present on the event.

Using the two inputs at the top you can alter the backgrounds for the event. Using the table on the bottom, you can change the ID of the characters present, the position at which the characters start (a slot from 0 to 5), whether the characters are shown when the event starts, and the index of the animations that they should play. You can add of remove characters using the buttons on the bottom.

To edit how the event plays out, you must modify the information on the **Script** tab. When opening that tab, you'll be able to see the current script for the event.

![[images/event-script.png]]

This scripts can either be written in [[Editing Events (DCC)|DCC syntax]] or [[EventScript]]. For users unexperienced with coding, EventScript is preferred as it's a lot more smiliar to written english. The downside is that it can only be imported into the game; already existing events cannot be exported to EventScript.

After editing the properties or the script of the event, you can preview the changes using either the `Preview DCC` event or `Preview EventScript` button. That depends on whether you've written the script using EventScript or DCC syntax.

If you're happy with the modifications you've made, press the corresponding save button.

**Note: if you've only modified the properties of the event, you should use the DCC buttons.**

