Since this LinkManager is still under development it comes as “portable” version. In this case it means 
you have to download the project and execute the  exe-file in the project directory.  Feel also free to 
join the developer team.

![](https://github.com/Gustice/AHK-LinkManager/blob/master/Images/ProjectFolder.png)

If you don’t whant to customize the LinkManager source you can just copy the compiled exe in an 
folder and execute it. All necessary files will be copied in this folder and you  can use it without the 
source overhead, which is displayed above.

![](https://github.com/Gustice/AHK-LinkManager/blob/master/Images/ProjectFolderStandAlone.png)

You will notice that an small folder symbol appears in your system tray. By hovering over it, it tells you 
it’s scriptname and version. The script is already ready to use.

![](https://github.com/Gustice/AHK-LinkManager/blob/master/Images/TrayIcon.png)

If you now hit the default hotkey-combination a default context menu will appear and give you a small 
impression of possible  items  in this manager. You will find submenus with links to  paths, URLs,  local 
executes (fear not, it is the command line interface) and different types of documents. 

![](https://github.com/Gustice/AHK-LinkManager/blob/master/Images/DefaultContextMenu.png)

Note,  that like in the case of the entry “WebSearch”  you can also place identical names to different 
paths. As long as they are located in different submenu branches they can be discriminated. 

But if you place two identical  named entries  (to different paths)  in one submenu,  both links will be 
display as one entry. And if you select it, both links will be opened (this is a potential hack if you want 
to open two path simultaneously with one entry).

To ensure that this LinkManager is started automatically with system startup, you can place a link to 
the exe in your startup-folder (just hit Win+R and type “shell:startup” then hit enter).