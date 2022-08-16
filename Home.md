Welcome to LaytonEditor wiki! Use the sidebar to navigate the wiki. If this is your first time using the editor, it is best to start with the [Getting Started](https://github.com/thatrandomstranger/LaytonEditor/wiki/Getting-Started) page.

## Downloading from releases (executable)

To download LaytonEditor, head to the [Releases](https://github.com/thatrandomstranger/LaytonEditor/releases) page and download the latest executable from the latest release. It might not be fully up to date with the master branch, but it is surely the most stable.

Note: Some antiviruses might flag the executable as a virus. That's because it is bundled with `pyinstaller`, which sometimes raises false positives. Ignore those false positives.

## Downloading from the master branch (python)

**Note: LaytonEditor requires Python3 (tested under 3.9, might not work on 3.10 due to wxpython [#2024](https://github.com/wxWidgets/Phoenix/issues/2024)).**

To install LaytonEditor, just clone the repository and install the required dependencies from the `requirements.txt` file. Then, to start the editor, run `laytonEditor.py` using python.

## Building to an executable (using pyinstaller)

To build and executable install `pyinstaller` using `pip`. Then run this command at the root directory:  
`pyinstaller .\laytonEditor.py --windowed --onefile --add-data "data_permanent;data_permanent"`
