# Building the .msi file



## Install Package
To build the project, you first need to download the ["Microsoft Visual Studio Installer Projects"](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2017InstallerProjects). After downloading, double-click to install. Note: you cannot have Visual Studio running while installing the Package.

## Adding the Setup to the project
In the solution explorer, right-click the solution and hit "Add..." then "New Project..." a window should open. There you search for "Setup Project" select the given entry, and hit "Next" in the bottom right corner (Or double-click the list entry). Name the Setup, for example: "betterAutostartSetup", hit "Create".

The Setup should now be added to the Solution.

## Setting up the file system
You now should see a White space open. On the left side, you'll see "File System on Target Machine" and on the right, "Application Folder", "User's Desktop" as well as "User's Programs Menu.
If you don't see this menu, have a look in your Solution Explorer and right-click the betterAutostartSetup, "View ->" "View File system".

Now open the "Application Folder" on the right side, then hit right click and choose "Add" then "Project Output" a window should open, select "Primary Output" and hit "Ok". A bunch of .dll files and the "Primary Output file" should now appear on the right side. Now right-click again, choose "Add" then "Folder" and name it "assets". Open the folder a second time, right-click again, select "Add" then "File" navigate to the place where the repository is, open the "assets" folder within the "betterAutostart" Solution and choose "betterAutostartIcon.ico".

On the left, open the "User's Desktop" Folder. Then, again, right-click on the right side, choose "Create new Shortcut" a window should open there, select the "Application Folder" and then the Primary Output, hit "Ok". Rename the shortcut, preferably "Better Autostart". Beneath the Solution Explorer in the properties window, double-click the icon and navigate through "Browse" -> "Application Folder" -> "assets" and choose the "betterAutostartIcon.ico" file.
The Icon should appear in the "current Icon:" list below. Select it and hit "Ok".

## Building it (finally)

Right-click on the "betterAutostartSetup" and hit "Rebuild" the console should be showing if the build went through or not, you can find the build .msi file within the file system of "betterAutostartSetup" in the explorer.

**NOTE: Please do not distribute this version due to missing support links and missing references, which I apply locally. This guide is there so you can modify it for yourself and install it on your machine.**