This plugin provides a command to automatically indent and prettify your fish code, powered by `fish_indent` (a program that comes with fish).
The indentation will respect your view's current tab size preferences, including your choice of spaces or tabs.

Under normal execution the entire file will be parsed, but by selecting some text before running the command you can limit the prettification to only that section or sections (multiple individual selection regions are permitted).

How to use
==========

There are several ways to run the command on the currently active fish file.

- Press `ctrl+alt+i`.
- Press your build system shortcut (`ctrl+b` by default), and if prompted select `fish - Indent and Prettify` in the quick panel.
- (Enable via [fish settings](Settings).) Save the file.
- Add your own keyboard shortcut by modifying the keymap (Preferences > Key Bindings) and adding a section like this:
    ```json
    { "keys": ["ctrl+alt+i"], "command": "do_fish_indent", "context":
      [
        {"key": "selector", "operator": "equal", "operand": "source.shell.fish"}
      ]
    }
    ```
    Just change the `ctrl+alt+i` string to whatever shortcut you like; refer to the official Sublime Text documentation on the topic of [key bindings](https://www.sublimetext.com/docs/3/key_bindings.html).

Troubleshooting
===============
If fish is installed in an unusual way on your system, you can configure its install directory in the [fish settings](Settings).

On Windows, the Cygwin/MSYS2 architecture is assumed to be the same as the Sublime Text architecture and then the usual Cygwin/MSYS2 install locations are automatically tested.
If you installed Cygwin/MSYS2 in a custom location, or the architecture differs from the Sublime Text architecture, this is a case when you must configure the fish install directory manually in the settings.
