The `plugin.xml` for `org.osate.ui` contains expression definitions that are intended to standardize adding
OSATE commands to the UI.  The are all named with the prefix `org.osate.ui.definition` and then are marked 
either `.private`, not meant to be used by 3rd parties, or `.public`.  The private definitions are mainly meant
to be used to define the public ones.  It is possible we may promote some to public if needed.  

## Public

* **`org.osate.ui.definition.public.instanceAnalysisCommandVisibility`** — `true` when the there are 1 or more selected objects and
*at least one of them* is a working set, AADL Project, folder in an AADL Project, an AAXL file, or an instantiatable component implementation.  
Meant for use in the `visibleWhen` clause of a command.
* **`org.osate.ui.definition.public.instanceAnalysisCommandEnabled`** `true` when there are 1 or more selected objects and *all of them* are one of
working set, AADL Project, folder in an AADL Project, an AAXL file, or an instantiatable component implementation.  Meant for use in the `enablecWhen` clause of a command.
* **`org.osate.ui.definition.public.inAadlPerspective`** — `true` when the AADL perspective is the active perspective.  For `enabledWhen` on
commands in the toolbar.

## Private

* **`org.osate.ui.definition.private.isAADLProject`** — `true` if the currently selected item is a project and the
project is either closed or an AADL project.
* **`org.osate.ui.definition.private.isAADLFolder`** — `true` if the currently selected item if a folder inside of an AADL project.
* **`org.osate.ui.definition.private.isInstanceFile`** — `true` if the currently selected item is an instance model (`.aaxl`) file.
* **`org.osate.ui.definition.private.isPackageFile `** — `true` if the currently selected item is an `.aadl` file that contains a `package` definition.
* **`org.osate.ui.definition.private.isPropertySetFile `** — `true` if the currently selected item is an `.aadl` file that contains a `property set` definition.
* **`org.osate.ui.definition.private.isInstantiatableEObjectURIWrapper`** — `true` if the currently selected item is an `EObjectURIWrapper` (in the 
navigator view) that wraps a `ComponentImplementation` that is not a `SubprogramImplementation` or `SubprogramGroupImplementation`.  That is, the
object represents a component implementation that may be instantiated.
* **`org.osate.ui.definition.private.isInstantiatableEObjectNode`** — `true` if the currently selected item is an `EObjectNode` (in the 
AADL outline view) that wraps a `ComponentImplementation` that is not a `SubprogramImplementation` or `SubprogramGroupImplementation`.  That is, the
object represents a component implementation that may be instantiated.
* **`org.osate.ui.definition.private.isSystemInstance`** — `true` if the currently selected item is a `SystemInstance`.  Meant to test the selection
in the instance model editor and instance model editor outline view.
* **`org.osate.ui.definition.private.isWorkingSet`** — `true` if the currently selected item in the AADL navigator is an Eclipse working set.
* **`org.osate.ui.definition.private.isWorkingSetOrOpenProject`** — `true` if the currently selected item in the AADL navigator is an Eclipse
working set or an open project (of any type).
