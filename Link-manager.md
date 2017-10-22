# Link manager

When you hit setup in your tray context menu (see chapter above) the LinkManager GUI appears.  Here
you can set up your link collection. The GUI is shown in the following picture, the control elements are 
discussed below.  Please note that the operation is also possible with short cuts which can be displayed 
with Show Shortcuts.

![](https://github.com/Gustice/AHK-LinkManager/blob/master/Images/LinkManagerGUI.png)

* Mode DropDown  In this drop down you can define which insert mode has to be applied on new elements. Three modes are possible: 
-  Prepend  ->  Inserts  new  element  before  a 
selected element
-  Insert  ->  tries  to  insert  new  element  inside  a 
selected element (this works only on sections)
-  Append  -> Inserts new element after  a selected 
element
The Mode is also illustrated in the picture below.
* Add  Section / Entity / Separator  This buttons invoke additional GUI elements to define new 
entries :
-  Section: Represents a submenu.
-  Entity: Represents an actual link.
-  Separator: Represents a separator.
* Modify   Modifies selected element.
* Remove  Deletes selected element.
* Move Up/Down  Moves the selected element within its level up or down.
* Cut / Paste  Cuts  selected  element  and  pastes  by  applying  selected mode in drop down menu.
* Undo  Reverts last changes.

After Setup you can confirm your configuration by clicking OK. This safes your menu tree in the ini-file.
Cancel will reject all changes.

Feel free to study the implementation in the source and ini-file. Many changes can be done after some 
study  of  the  applied  structure  much  faster  by  using  the  editor  to  edit  the  ini-file.  There  are  also 
checking routines implemented to check the ini-file  on startup  for recursions and duplets so don’t 
worry.

Be careful and save your menu structure frequently when you are applying major changes. The depth 
of the undo-stack was never tested.

The following picture shows the particular context menu for the default configuration which is also 
shown in the Manager GUI picture above.

![](https://github.com/Gustice/AHK-LinkManager/blob/master/Images/DefaultContextMenu.png)

## Adding a section
If you hit the  Add Section  button a simple input box will appear which asked you for the intended name. 
Please note that the new section is displayed in bold. You should add your desired entities immediately 
since you can’t differ  an empty section from a simple entity later (only much later, when you click on 
an empty submenu).

![](https://github.com/Gustice/AHK-LinkManager/blob/master/Images/AddNewSectionGUIDialogue.png)

## Adding an Entity
If you hit the Add  Entity  button  a more sophisticated  input box will appear which asked you for the 
intended name and path. 

You can browse to your desired paths by hitting the buttons below, or by simply copying some path in 
the path field. But you can also paste URLs in this text field.

![](https://github.com/Gustice/AHK-LinkManager/blob/master/Images/AddNewEntityGUIDialogue.png)

## Modifying entities
If you hit modify dependent on the selected entity, either the add Entity or the add section dialogue 
will appear, where you have to change the entity name. 