As mentioned before you can also  put new entities directly in the  MyLinks.ini-file.  Copy a backup of 
your old file in case you don’t have an idea how to revert changes if everything crashed.

The ini-file is organized in sections and keys:

In the first section [User_Config]  you may only change the ShortKey-key.  The Rook-key points to the 
root section and shouldn’t be changed.

In the section [Menu_Root]  further keys determine ether further sections or entities.  Take time to
study the default example. You will see a pattern very quickly and be able to make changes directly in 
the ini-file.

After you modified the ini-file you  have to  restart the  script in order to apply  your changes in the 
context menu.

By startup some routines check the ini-file for recursions and duplet sections and warn you in that 
case, so you will find a bug or misrouting easily. 