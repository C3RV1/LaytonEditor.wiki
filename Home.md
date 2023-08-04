Welcome to LaytonEditor wiki! Use the sidebar to navigate the wiki. If this is your first time using the editor, it is best to start with the [Getting Started](https://github.com/thatrandomstranger/LaytonEditor/wiki/Getting-Started) page.

## Downloading from releases (executable)

To download LaytonEditor, head to the [Releases](https://github.com/thatrandomstranger/LaytonEditor/releases) page and download the latest executable from the latest release. It might not be fully up to date with the master branch, but it is surely the most stable.

Note: Some antiviruses might flag the executable as a virus. That's because it is bundled with `pyinstaller`, which sometimes raises false positives. Ignore those false positives.

## Downloading from the master branch (python)

**Note: LaytonEditor requires Python3 (developed under 3.9).**

To install LaytonEditor, just clone the repository and install the required dependencies from the `requirements.txt` file using `pip install -r requirements.txt`. Run `python setup.py build_ext --inplace` to build the cython extensions needed for audio compression. Then, to start the editor, run `python laytonEditor.py`.

## Building to an executable (using pyinstaller)

First, follow the instructions above to install the requirements and build the cython extensions needed. To build and executable install `pyinstaller` using `pip`. Then run this command at the root directory:

```bash
pyinstaller .\laytonEditor.py --windowed --onefile --add-data "data_permanent;data_permanent" --additional-hooks-dir=.
```
