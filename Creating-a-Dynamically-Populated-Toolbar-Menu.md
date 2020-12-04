This note explains how to create a toolbar component that is a dynamically populated menu.  Specially, I am trying to duplicate the behavior of menus like the "Run" and "Debug" launch configuration menus.  Below I described how to produce the toolbar and menu displayed here (with the "gears" icon):

`put image here`

I found the following the resources that attempt to explain how to do this:
* https://www.vogella.com/tutorials/EclipseCommands/article.html
* https://stackoverflow.com/questions/29391336/eclipse-how-to-get-the-menumanager-for-a-specific-menu-id-defined-in-plugin-xml
* https://wiki.eclipse.org/Menu_Contributions/Populating_a_dynamic_submenu
* https://wiki.eclipse.org/FAQ_How_do_I_make_menus_with_dynamic_contents%3F

Ultimately, I found the article from Vogella to be the most helpful, but none of them really explain what is going on very well.  I found some strange behavior in how the API of one the classes is called (see below) that could use clarification, but I none seems to available.

## Create the toolbar and command

Create the toolbar and the menu command item via a `menuContribution` in the `org.eclipse.ui.menus` extension point:

```
<?xml version="1.0" encoding="UTF-8"?>
<?eclipse version="3.0"?>
<plugin>

    <!-- ... -->

    <extension
          point="org.eclipse.ui.menus">

       <!-- ... -->

       <menuContribution
             locationURI="toolbar:org.eclipse.ui.main.toolbar?after=additions">

          <!-- ... -->

          <toolbar
                id="org.osate.ui.rerunAnalysisToolbar"
                label="Rerun analysis">
             <command
                   commandId="org.osate.ui.rerunLastAnalysis"
                   icon="icons/rerun_analysis.gif"
                   label="Rerun analysis"
                   style="pulldown"
                   tooltip="Rerun the last analysis">
             </command>
          </toolbar>

          <!-- ... -->

       </menuContribution>
    </extension>
</plugin>
```

Of note:
* We create a new toolbar named `org.osate.ui.rerunAnalysisToolbar`.
  - The toolbar is located (by default) after the toolbar `org.eclipse.ui.main.toolbar`.
* Inside the `toolbar` we create a `command` named `org.osate.ui.rerunLastAnalysis`.
  - The command `style` must be `pulldown`.

## Populate the menu

The menu is marked as having dynamic content by adding a `dynamic` member to the just-defined pulldown command:

```
<?xml version="1.0" encoding="UTF-8"?>
<?eclipse version="3.0"?>
<plugin>

    <!-- ... -->

    <extension
          point="org.eclipse.ui.menus">

       <!-- ... -->

       <menuContribution
             allPopups="false"
             locationURI="menu:org.osate.ui.rerunLastAnalysis">
          <dynamic
                class="org.osate.ui.handlers.DynamicMenuTest"
                id="org.osage.ui.rerunDynamic">
          </dynamic>
       </menuContribution>
    </extension>
</plugin>
```

Of note:
* The `locationURI` of the menu contribution names the `command` declared above.
* The `dynamic` element references a `class` that is used to provide the menu contents.  This class must extend `org.eclipse.jface.action.ContributionItem`.


