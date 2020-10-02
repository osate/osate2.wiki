Global scope must be fully implemented for the annex, delegate to core global scope provider.

## Outline Tree Providers

The outline tree provider for the annex sublanguage needs to extend from `BackgroundOutlineTreeProvider` (_not_ `DefaultOutlineTreeProvider`).  This allows the outline tree to be build in a separate thread from the UI thread.  The main AADL outline tree provider runs in the background, so the annex threads must also.

Converting an outline tree provider to extend from `BackgroundOutlineTreeProvider` takes a little work because it does not use the `PolymorphicDispatcher` hack that `DefaultOutlineTreeProvider` uses.  

You need to make sure the label provider for your sublanguage implements `ILabelProviderImageDescriptorExtension`.  I'm pretty sure this happens for free in Xtext as `org.eclipse.xtext.ui.label.AbstractLabelProvider` implements it.
