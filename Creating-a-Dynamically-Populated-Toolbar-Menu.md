This note explains how to create a toolbar component that is a dynamically populated menu.  Specially, I am trying to duplicate the behavior of menus like the "Run" and "Debug" launch configuration menus.  Below I described how to produce the toolbar and menu displayed here (with the "gears" icon):

gggg

I found the following the resources that attempt to explain how to do this:
* https://www.vogella.com/tutorials/EclipseCommands/article.html
* https://stackoverflow.com/questions/29391336/eclipse-how-to-get-the-menumanager-for-a-specific-menu-id-defined-in-plugin-xml
* https://wiki.eclipse.org/Menu_Contributions/Populating_a_dynamic_submenu
* https://wiki.eclipse.org/FAQ_How_do_I_make_menus_with_dynamic_contents%3F

Ultimately, I found the article from Vogella to be the most helpful, but none of them really explain what is going on very well.  I found some strange behavior in how the API of one the classes is called (see below) that could use clarification, but I none seems to available.

