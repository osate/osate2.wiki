You must initialized the AADL meta model:

final Injector injector = new Aadl2StandaloneSetup().createInjectorAndDoEMFRegistration();
If you want to use instance models then you must initialized the meta model for that too:

Resource.Factory.Registry.INSTANCE.getExtensionToFactoryMap().put("aaxl2", new Aadl2ResourceFactoryImpl());
InstancePackage.eINSTANCE.eClass();
Get the resource set from the Injector obtained from initializing the AADL meta model:

final XtextResourceSet rs = injector.getInstance(XtextResourceSet.class);
Load resources using ResourceSet.getResource() and Resource.load().

It's a good idea to validate the model to make sure it doesn't have errors or cross-reference issues:

IResourceValidator validator = ((XtextResource) resource).getResourceServiceProvider()
        .getResourceValidator();
List<Issue> issues = validator.validate(resource, CheckMode.ALL, CancelIndicator.NullImpl);
for (Issue issue : issues) {
    System.out.println(issue.getMessage());
}
To actually get have the Annex extension information registered so that they can be parsed/bound/unparsed, etc., there are two options. The information can be read from plugin.xml files in the plug-ins, or the annex can be explicitly registered using an API.

To read the information directly from the plug-ins, you need to call

EcorePlugin.ExtensionProcessor.process(null);
before loading any AADL resources that use annexes. This call can be slow because it looks through all the jar files on the classpath to find all the plugin.xml files and process them. Additionally, you must make sure the plug-in jar file containing the annex you want is on the classpath when you run the program.

Alternatively, you can add the annex using a method call to explicitly register the components necessary to process the annex. The easiest way to do this is to use the AnnexRegistry.registerAnnex() method, e.g.,:

// Add the EMV2 annex handling
AnnexRegistry.registerAnnex("EMV2", new EMV2AnnexParser(), new EMV2AnnexUnparser(),
        new EMV2AnnexLinkingService(), null, null, null, null, null);
There should be one call to registerAnnex for each annex that you need to handle.

The projects standalone programs should still be created as Plug-In Projects and not regular Java projects. This makes handling the dependencies easier.

A project that uses the declarative model should depend on the plug-in org.osate.xtext.aadl2.
If it also uses the instance model it should additionally depend on org.osate.aadl2.
A project that uses annexes must also depend on org.osate.annexsupport as well as each plug-in that handle an annex that it is interested in, e.g., org.osate.xtext.aadl2.errormodel.