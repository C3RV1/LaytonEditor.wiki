An event is composed of the following:
- A top and bottom image id.
- Up to 8 characters (character id, slot, animation and whether it is visible).
- Commands which play in sequence

## Opening an Event on the editor

Each event is identified with an id consisting of 5 numbers (ex: `10030`).

All the events used in the game are located under `data_lt2/event` inside one the plz containers. Each container has a dedicated range of events. For example, container `ev_d10.plz` contains all events with id `10xxx`. Inside the container the events are named `eXX_XXX.gds` (ex: event `10030` is named `e10_030.gds`).

![event](https://user-images.githubusercontent.com/29832564/170683967-10d869fb-da2a-46ec-b3b1-b27ae487c5e1.png)

After opening an event by clicking on it, the previewer will start playback of the event, similar to what it would look in game (it's not 100% accurate). At the right of the filesystem a text editor will open showing the code of the event in DCC format (see [Editing Events (DCC)](https://github.com/thatrandomstranger/LaytonEditor/wiki/Editing-Events-(DCC))). The DCC code can be generated from the rom and can also be saved to the rom.

A menu will also be opened at the top with the following options:
* Apply changes DCC: Apply the changes to the previewer parsing the code as [Event DCC](https://github.com/thatrandomstranger/LaytonEditor/wiki/Editing-Events-(DCC)) (without saving).
* Apply changes EventScript: Apply the changes to the previewer parsing the code as [EventScript](https://github.com/thatrandomstranger/LaytonEditor/wiki/EventScript) (without saving).
* Save changes DCC: Save the changes parsing the code as [Event DCC](https://github.com/thatrandomstranger/LaytonEditor/wiki/Editing-Events-(DCC)).
* Save changes EventScript: Save the changes parsing the code as [EventScript](https://github.com/thatrandomstranger/LaytonEditor/wiki/EventScript).
* Edit Visually: Open the [Visual Event Editor](https://github.com/thatrandomstranger/LaytonEditor/wiki/Visual-Event-Editor).

Note: For people not familiar with coding it is far easier to code in [EventScript](https://github.com/thatrandomstranger/LaytonEditor/wiki/EventScript), although it can only be imported into the game, not exported from the game.