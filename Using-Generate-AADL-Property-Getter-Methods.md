# Using Generate AADL Property Getter Methods

We now have the ability [to generate Java classes that simplify access to AADL property associations](https://github.com/osate/osate2/wiki/Properties-Code-Generator).  This methods are meant to replace the ad hoc manner in which property associations were looked up in the past, and provide a uniform mechanism for manipulating the returned property values.  The generated methods rely on a small set of supporting data type classes in the package `org.osate.pluginsupport.properties` in the project `org.osate.pluginsupport`.
