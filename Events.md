An event is a sequence in which characters talk to each other, and are the main way to show story in a Layton2 game.

Each event is represented with an id consiting of 5 numbers (ex. 10030). It also has the following information:
- A top and bottom image id.
- Up to 8 characters (character id, slot, animation, visibility).
- Commands which play in sequence.

## Opening an Event on the editor

When unfolding the event category, a list of the event groups will be presented. Each event group groups the events according to the first to digits of its id, as to not clutter the editor.

[[images/event-top-list.png]]

When opening an event group, all of its child events will be listed.

[[images/event-unfolded-list.png]]

When clicking on an event, the previewer will start playing that event and the right panel of the editor will allow modifying the information contained on that event.

Upon opening an event, you'll find two tabs:
- Properties (event name, initial images for the top and bottom screen, the sound profile that should play, the characters in the event...)
- Visual Script (all the steps to reproduce the event)

There are also two buttons for adding and removing characters on the properties tab and Preview and Save buttons at the bottom, which let you play the event in the previewer.

![[images/Pasted image 20230618123210.png]]

From the list below the event properties, you can modify the characters that appear in the event as well as their state when the event starts. Each character has:
- An ID, which determines which character will be used. These can be selected from a list of characters. The names of the characters can be changed by using the `Character ID to Name Table` in the `Settings` menu.
- A position on the screen.
- Whether it is shown or not when the event starts.
- Its initial animation, as a number. You can look these up in the characters sprite. (In the future, the animation names will show here too.)

## Visual Script

The script consists on a list of steps the game will follow to play the event.

![[images/Pasted image 20230618123718.png]]

When clicking on any of the elements on the list, a panel will open at the right from which you'll be able to modify that step.

![[images/Pasted image 20230618123805.png]]

Steps can be dragged to be rearranged.

By right-clicking on the script list, it is possible to delete any step, clear all steps, or to add one.

![[images/Pasted image 20230618124024.png]]

By activating the `Advanced Mode` on the `Settings` menu, you'll be able to modify even steps which are not recognized by the program, and to add steps which are not currently supported as `Unknown` steps (last in the list). These are modified as [[DCC Syntax|DCC functions]]. As these are not yet supported by the editor, using them might break the game.

![[images/Pasted image 20230618124213.png]]

An example of editing one of these steps:

![[images/Pasted image 20230618124440.png]]