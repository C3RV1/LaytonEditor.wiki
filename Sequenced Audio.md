Sequenced Audio files are the equivalent as MIDI files. They contain different tracks of musical notes that should play. For example, this makes it possible to record the sound of a piano key once and use that sample to create a song by changing the pitch of this sample.

## Opening a Sequenced Audio file in the editor

After opening a Sequenced Audio file, you'll see the audio previewer in the LaytonEditorPreviewer.

![[images/sequenced-audio-open.png]]

The previewer might take a second or two to load as its dynamically generating a soundfont for the file.

Playback can be toggled by clicking the headphones on the previewer.

Right clicking the file on the editor will give three options: exporting and importing from MIDI and exporting the instruments as a SoundFont2 file (.sf2). Any of these options will open a file dialog for performing the action.

![[images/sequenced-audio-context-menu.png]]

## Note of looping

Looping is not a feature supported by the standard MIDI format. However, Sequenced Audio files support it.

To represent the start of a loop in MIDI, the LaytonEditor creates a [midi meta text event](https://www.recordingblogs.com/wiki/midi-text-meta-message) with the text `start_loop`. When parsing back from MIDI, this event will be used to set the start of the loop.

To add this event to a MIDI file or change its position, you'll need to use a tool specialized for MIDI event editing.