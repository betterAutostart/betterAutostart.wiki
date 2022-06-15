# Term and property explanation
Explanation of terms used within the whole wiki and description of properties found in the given windows in the app.

## Autostart Profiles
Autostart Profiles are the groups that contain the Executables ([see below](#Executables)) and some properties,

 1. Autostart with App [If checked, starts profile immediately when BetterAutostart is launched]
 2. Execute as Admin [If checked, executes ALL Executables within as Administrator]

### Hotkey Settings
Hotkeys are not yet implemented but will be soon.


## Executables
An Executable is a path to a program, file, or also program shortcut ([see below](#executable-paths)). It also inherits some properties which can be useful:

 - Path [The system path hinting at the executable] ([see below](#executable-paths))
 - Name [You can individually rename the executable, so there isn't "word.exe" listed, more like "Word" for example]
 - Execute as admin [If selected, executes the linked executable as Admin if permission is granted]
 - Auto Restart [If the Executable may crash or something else happens and the system can't find it running, it will be relaunched within 1sec]


## Executable Paths
You can add almost everything, which can be executed (e.g. .exe, .bat, .msi, .docx, .pdf). But not everything can be closed if you hit the "Stop" Button, for example, .pdf files can be opened via the "Start" button on the profile but not closed. Due to the System not having any access to the .pdf file after opening.

## Editing-/Removing Executables 
You might ask how to edit a single executable, simply, when you're editing a profile, right-click on an executable in the list and select "Edit..." or if you want to remove it, just hit "Remove" in the context menu.