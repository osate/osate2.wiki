# Using Generate AADL Property Getter Methods

We now have the ability [to generate Java classes that simplify access to AADL property associations](https://github.com/osate/osate2/wiki/Properties-Code-Generator).  This methods are meant to replace the ad hoc manner in which property associations were looked up in the past, and provide a uniform mechanism for manipulating the returned property values.  The generated methods rely on a small set of supporting data type classes in the package `org.osate.pluginsupport.properties` in the project `org.osate.pluginsupport`.  

Most of the existing property association lookups are performed using methods in `GetProperties`.  A major problem with some of these methods is that they do more than just get the property value.  They may also 
* Attempt to get the value from multiple property associations
* Silently fall back on default values
* Convert the units of a numerical value
* Retrieve just the first element of a list value
* Perform similar trickery with range values

I have recently changed the flow analysis, bus load analysis, and several smaller packages to use the generated property getters for the standard AADL and SEI property sets.  The packages for these getters are in the projects `org.osate.aadl2.contrib` and `org.osate.contribution.sei`, respectively.

Here I provide guidance on using the generated methods based on my experience. 

