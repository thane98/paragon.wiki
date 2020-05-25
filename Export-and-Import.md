# Introduction
Paragon offers a way to export and import module entries as well as FE14 supports and dialogue. You can use this feature to make your changes available to others even if they have already modified their game. In other words, this can help you make your hack compatible with other hacks.

## Export Steps
1. Make your changes.
2. From the main window, go to the "File" menu and click "Export".
3. Select the module, support, and dialogue entries you want to export. Selecting a module property without selecting its parent will export the property alone. You can use this to export small changes without overwriting an entire module entry.
4. Click the "Export" button and select a save destination.
5. Close the window. If you checked "Remember selections", Paragon will remember your selections the next time you open the export window.
6. Distribute the file you saved.

## Import Steps
1. Open a project.
2. From the main window, go to the "File" menu and click "Import".
3. Select a changes file (produced through the export steps outlined above).
4. If the import succeeded, you will see an "Import succeeded" message in the status bar.

## Caveats
Most modules rely on "keys" to identify an entry for export and import. Keys refer to unique strings like PIDs, IIDs, etc. If entries in a module have identical keys, imported changes will always go to the first entry. Long story short, always give entries unique keys.

Conversations, chapters, and voice sets do not support export currently. You will need to distribute these like normal.