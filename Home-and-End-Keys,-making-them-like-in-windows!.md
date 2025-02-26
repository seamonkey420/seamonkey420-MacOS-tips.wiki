### This will change how the End and Home keys work in MacOS, makes them work how they do in Windows.

Found on the web (Not author/poster)

Equivalent to windows in macos is:

FN+Left arrow (home)
FN+Right arrow (end)

------------------------------------------------------------------------------------------------------
The instructions, in case the web link goes down:

Open up terminal in MacOS

`mkdir -p ~/Library/KeyBindings`

`nano ~/Library/KeyBindings/DefaultKeyBinding.dict`

The seasoned programmer could just go vi ~/Library/KeyBindings/DefaultKeyBinding.dict or more likely vim, but for the rest of us, nano works like a regular text editor:  nano ~/Library/KeyBindings/DefaultKeyBinding.dict
 
In the empty file you just opened, copy and paste the following:

`{`
`/* Remap Home / End keys */`

`/* Home Button*/`
`"\UF729" = "moveToBeginningOfLine:";`

`/* End Button */`
`"\UF72B" = "moveToEndOfLine:";`

`/* Shift + Home Button */`
`"$\UF729" = "moveToBeginningOfLineAndModifySelection:";`

`/* Shift + End Button */`
`"$\UF72B" = "moveToEndOfLineAndModifySelection:";`

`/* Ctrl + Home Button */`
`"^\UF729" = "moveToBeginningOfDocument:";`

`/* Ctrl + End Button */`
`"^\UF72B" = "moveToEndOfDocument:";`

`/* Shift + Ctrl + Home Button */`
`"$^\UF729" = "moveToBeginningOfDocumentAndModifySelection:";`

`/* Shift + Ctrl + End Button*/`
`"$^\UF72B" = "moveToEndOfDocumentAndModifySelection:";`
`}`


Having pasted it into the file, press ctrl + x and answer with y when you get the question if you want to save.
 
Well that’s it. Now you have successfully remapped the home and en button for macOS. You need to restart to make the changes happen.

Combine this with SaneSideButtons and my windows to mac migration was complete!!