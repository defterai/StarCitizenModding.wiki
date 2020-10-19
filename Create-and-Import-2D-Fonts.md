# Create and edit fonts

_Work in progress..._

# Import and export game fonts

## Prepare work environment

- Install JPEXS Free Flash Decompiler (installer can be found in modding tools package `apps/ffdec_11.2.0_setup.exe`)

## Import TrueType (.ttf) or system fonts into game files

- Open game file with fonts `.swf`/`.gfx` by Decompiler
- Search `fonts` section in left browse panel and expand it
- Select font and check in characters list or preview image that all needed glyph is present
- In case some glyph is missing press `Embed...` button and choose in appeared dialog any installed in system font or font from `.ttf` file 
- Select which glyph ranges you want to import (please **DO NOT** import all glyph to reduce localization package size) or type in bottom input field characters
- Solve any conflicts as you need
- Repeat steps above for all fonts inside file and all files with fonts

## Export game font to TrueType (.ttf) font file
- Open game file with fonts by Decompiler
- Search `fonts` section in left browse panel and expand it
- Select fonts to export, by right mouse click open popup menu and press `Export selection`
- Choose export format `TTF` and press `OK` button
- Select directory for export in dialog and press `Open` button