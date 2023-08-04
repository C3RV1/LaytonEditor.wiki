Streamed Audio files are the equivalent of WAV or mp3 files on the Layton2 ROM.

## Opening a Streamed Audio file on the editor

After opening a Streamed Audio file, you'll see the audio previewer in the LaytonEditor Previewer.

[[images/streamed-audio-open.png]]

As the icon says, touching the headphones will toggle playing the streamed audio file.

[[images/streamed-audio-play.png]]

The slider at the bottom is used to turn up (to the right) or down (to the left) the volume.

Right clicking the audio file will show options for importing from and exporting to WAV.

[[images/streamed-audio-context-menu.png]]

Any of these two options will open a file dialog for performing the action. Importing and exporting streamed audio files might be a slow process, so a progress dialog will show up for both actions.

[[images/streamed-audio-export.png]]

[[images/streamed-audio-import.png]]

The progress dialog will say `Decoding SADL...` when exporting the file and `Encoding WAV...` when importing a file. Note that these processes consume quite a bit of CPU, so as to speed up the process, especially encoding.

Note: Looping is not yet supported.