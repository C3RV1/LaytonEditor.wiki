This documentation explains how to make use of the code patcher to modify the game's Code.

Contents:
- Perequisites
- Using the patcher
- Writing code hacks

## Perequisites
To make use of the patcher you first need to install devkitpro. This is used to compile the patches. A guide to get started using Devkitpro can be found here: https://devkitpro.org/wiki/Getting_Started
You will also need a reverse engineering tool to find the right adresses to put your code hacks. You can use ghidra for this purpose: https://ghidra-sre.org/

## Using the patcher
Currently, there isn't a tool yet to run the patcher, but you can quickly make a build script like so:
```python
from utility.asmpatcher import patch_arm9
from formats.filesystem import NintendoDSRom

rom = NintendoDSRom.fromFile("<path to your rom>")
rom.arm9 = patch_arm9(rom.loadArm9().save(compress=False), "<path to the patch directory>")
rom.saveToFile("<path to where you want to save the new rom>")
```
This will create a new rom with your code patches applied. To run your code hack, you will need to use an emulator. I recommend No$GBA Debugger or melonDS 8, as they allow you to see the debug messages.

## Writing code hacks
You can write your code hacks in C/C++. To make hooks you will need to make use of <hooks.h>, which allows you to use macros to implement your hooks.
Types of hooks:
- REPL: Replaces the instruction at the given address with a branch to your function.
- RT_REPL: Same as above, but allows you to specify a return type.
- ESCP: Doesn't link the return address, so it skips the rest of the function your hooking from.
- HOOK: Makes sure the original instruction still gets run, and saves the registers before executing your function as to not disturb the original code. Make sure only to use this on instructions without a relative address in them, as those instructions will fail when hooked.
- OV....: Same as above, but allows you to specify the overlay if your not hooking from the arm9 binary.
Example of a hook:
```c
OVHOOK(2, 0x02068ca4) {
    puts("Hello, World!\n");
}
```
You can find more examples in the current source files in the patch directory.