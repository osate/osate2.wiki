For cross-references to work between the models, we must pretend that the files are organized as a project. For example, here we create a project "foo" that is in the directory aadl_files of the current directory:

<pre>
// URI mapping for loading files this defines the "workspace" needed to resolve relative references
String wsRoot = Paths.get(".").toAbsolutePath().normalize().toString();
EcorePlugin.getPlatformResourceMap().put("foo", URI.createFileURI(wsRoot + "/aadl_files/"));
</pre>

The upshot of this is that when we load the files we refer to them as being in `foo `and not in `aadl_files`. So for example, if the names are being passed on the command line, they should be named `foo/test.aadl` even though they are located in `aadl_files/test.aadl`.

(In the future, there should probably be some library methods to make this process more transparent to the user of the program, but right now we don't have enough experience with how this is going to work in practice.)

As with annexes, there are two ways to proceed with finding the contributed resources.
1. They can searched for in the plug-ins, or
1. They can explicitly loaded by the application

To get the list of contributed resources from the plug-ins on the classpath, use

<pre>
EcorePlugin.ExtensionProcessor.process(null);
final List<URI> contributed = PluginSupportUtil.getContributedAadlAsClasspath();
</pre>

This is the same `process()` method as for annexes. It only needs to be called once for the entire program to make sure that all the `plugin.xml` files are read and processed. The method call `PluginSupportUtil.getContributedAadlAsClasspath()` gets the URIs to all the contributed resources as `classpath:/` URIs. You just add them to the resource set as you any other resource:

</pre>
        for (final URI uri : contributed) {
            rs.getResource(uri, true);
        }
</pre>

When executing the program you need to make sure the plug-in jar files containing the contributed resources you need are on the classpath. You also need to have the the jar for `org.osate.pluginsupport` on the classpath because it contains the schema for the contributed aadl extension.

Searching all the plug-ins on the classpath can be slow, so it may be better to simply name the needed contributed resources directly. To do this you just create your own `classpath:/` URIs. For example, if you need the resources `AADL_Project.aadl` and `Programming_Properties.aadl` you would use code like the following:

<pre>
final String jar = "classpath:/";
final String path = "resources/properties/Predeclared_Property_Sets/";

final URI psURI1 = URI.createURI(jar + path + "AADL_Project.aadl");
final URI psURI2 = URI.createURI(jar + path + "Programming_Properties.aadl");

rs.getResource(psURI1, true);
rs.getResource(psURI2, true);
</pre>

Note that you need to know the location of the contributed resource within the jar file.

Again, at runtime you need to make sure that the plugin jar file containing the contributed resources is on the classpath.

When directly loading the contributed resource, you must also set up the URI mappings to map the plug-in to the jar file. This is necessary so that names in instance models can be resolved correctly. (The URI map is set up by the `process()` method when loading information from the `plugin.xml` files.)

<pre>
// set up URI mappings for reference resolution
final Map<URI, URI> uriMap = rs.getURIConverter().getURIMap();
// mapped URIs end in '/' => prefix mapping
uriMap.put(URI.createPlatformPluginURI("/org.osate.workspace/", false), URI.createURI(jar));
</pre>

Here `jar` still refers to `"classpath:/"` as above. Here we map `org.osate.workspace` because that is the plug-in that contains the contributed resources we are using. If we were using contributed resources from other plug-ins we would have to map those plug-ins as well.

(Again, should any one ever write a real program that uses this stuff we should probably create some library methods to help out with this process.)