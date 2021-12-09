# Install Package
To build the project you first need to download the ["Microsoft Visual Studio Installer Projects"](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2017InstallerProjects). After downloading double-click to install. Note: you cannot have Visual Studio running while installing the Package.

# Adding the Setup to the project
In the solution explorer right click the solution and hit "Add..." then "New Project..." a windows should open, there you search for "Setup Project" select the given entry, hit "Next" in the bottom right corner (Or double click the list entry). Name the Setup, for example: "betterAutostartSetup", hit "Create".

The Setup should now be added to the Solution.

# Setting up the file system
You now should see a White space opened, on the left side you'll see "File System on Target Machine" and on the right, "Application Folder", "User's Desktop" aswell as "User's Programs Menu.
If you don't see this Menu have a look in your Solution Explorer and right click the betterAutostartSetup, "View ->" "View Filesystem".

Now open the "Application Folder" on the right side, then hit right click and choose "Add" then "Project Output" a window should open, choose "Primary Output" and hit "Ok". a bunch of .dll files and the "Primary Output file" should appear on the right side now. Now right click again, choose "Add" then "Folder" name it "assets" open the folder right click again, choose "Add" then "File" navigate to the place where the repository is open the "assets" folder within the "betterAutostart" Solution and choose "betterAutostartIcon.ico".

On the left open the "User's Desktop" Folder then, again, right click on the right side, choose "Create new Shortcut" a window should open there choose the "Application Folder" and then the Primary Output, hit "Ok". Rename the shortcut, preferibly "Better Autostart". beneth the Solution Explorer in the Propertie window double click the icon and navigate through "Browse" -> "Application Folder" -> "assets" and choose the "betterAutostartIcon.ico" file.
The Icon should now appear in the "current Icon:" list down below. Select it and hit "Ok".

# Building it (finally)

Right click on the "betterAutostartSetup" and hit "Rebuild" the console should be showing if the build went through or not, you can find the builded .msi filewithin the file system of "betterAutostartSetup" in the explorer.