# Overview
The main window is the hub for your project. Everything else can be reached through this screen.

# Menu
## Save
Save all changes to the project directory. Note that this will ONLY save changed files. All unmodified files will be ignored.

## Close
Close the current project without saving any changes and return to the project creation screen.

## Quit
Exit the program without saving any changes.

# Modules Tab
The list displays all available modules. By double clicking or pressing enter on an entry in the list, you can launch the editor for that module. If a module applies to a specific file, the editor will launch immediately. If a module applies to multiple files, you will be asked to select a file. The selected file **must** be in either the ROM directory or the patch directory. If the selected file is valid, the editor will open.

The search field can be used to filter the modules list by name.

# Open Files Tab
The open files list displays all files that Paragon currently has open. If a file only is required by unique modules (ie. modules that target a specific file), then it cannot be closed. If a file is only required by common modules, then it can be closed by selecting it and clicking the "Close" button. Doing so will close the file and abort all changes by modules that affect that file.