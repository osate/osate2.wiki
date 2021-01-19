# OSATE Command Categories

**This list is accurate as of OSATE 2.9.1**.

Below is a list of categories in OSATE, as well as the commands assigned to that given category.

- [OSATE Command Categories](#osate-command-categories)
  - [ALISA Requirements](#alisa-requirements)
  - [Code Generation Category](#code-generation-category)
  - [Layout](#layout)
  - [OSATE Analyses](#osate-analyses)
  - [OSATE Diagram Editor](#osate-diagram-editor)
  - [OSATE Modeling](#osate-modeling)
  - [OSATE Wizards](#osate-wizards)
  - [Simulink Category](#simulink-category)
  - [Tool](#tool)


## ALISA Requirements

| Command ID                             | Package            |
| :------------------------------------- | :----------------- |
| org.osate.reqtrace.requirementsTracing | org.osate.reqtrace |
| org.osate.reqtrace.requirementsReport  | org.osate.reqtrace |

## Code Generation Category

| Command ID                               | Package                   |
| :--------------------------------------- | :------------------------ |
| org.osate.codegen.checker.commands.check | org.osate.codegen.checker |

## Layout

| Command ID                                   | Package      |
| :------------------------------------------- | :----------- |
| org.osate.ge.commands.arrangeInGrid          | org.osate.ge |
| org.osate.ge.commands.arrangeInCircle        | org.osate.ge |
| org.osate.ge.commands.distributeVertically   | org.osate.ge |
| org.osate.ge.commands.distributeHorizontally | org.osate.ge |
| org.osate.ge.commands.matchWidth             | org.osate.ge |
| org.osate.ge.commands.matchHeight            | org.osate.ge |
| org.osate.ge.commands.matchSize              | org.osate.ge |
| org.osate.ge.layoutDiagram                   | org.osate.ge |
| org.osate.ge.layoutContents                  | org.osate.ge |
| org.osate.ge.removeBendpoints                | org.osate.ge |

## OSATE Analyses

| Command ID                                                              | Package                                         |
| :---------------------------------------------------------------------- | :---------------------------------------------- |
| org.osate.analysis.architecture.unusedclassifiers.findUnusedClassifiers | org.osate.analysis.architecture                 |
| org.osate.analysis.architecture.checkConnectionBindingConsistency       | org.osate.analysis.architecture                 |
| org.osate.analysis.architecture.portConnectionConsistency               | org.osate.analysis.architecture                 |
| org.osate.analysis.architecture.checkA429PortConnectionConsistency      | org.osate.analysis.architecture                 |
| org.osate.analysis.architecture.propertyTotals                          | org.osate.analysis.architecture                 |
| org.osate.analysis.architecture.checkBindingConstraints                 | org.osate.analysis.architecture                 |
| org.osate.analysis.flows.checkFlowLatency                               | org.osate.analysis.flows                        |
| org.osate.analysis.resource.budgets.notBoundResourceAnalysis            | org.osate.analysis.resource.budgets             |
| org.osate.analysis.resource.budgets.boundResourceAnalysis               | org.osate.analysis.resource.budgets             |
| org.osate.analysis.resource.budgets.powerAnalysis                       | org.osate.analysis.resource.budgets             |
| org.osate.analysis.resource.budgets.BusLoadAnalysis                     | org.osate.analysis.resource.budgets             |
| org.osate.analysis.resource.management.checkPriorityInversion           | org.osate.analysis.resource.management          |
| org.osate.analysis.resource.management.schedule                         | org.osate.analysis.resource.management          |
| org.osate.analysis.resource.management.binpack                          | org.osate.analysis.resource.management          |
| org.osate.modelstats.ui.countcomponents                                 | org.osate.modelstats.ui                         |
| org.osate.aadl2.errormodel.analysis.fha                                 | org.osate.aadl2.errormodel.analysis             |
| org.osate.aadl2.errormodel.analysis.faultImpact                         | org.osate.aadl2.errormodel.analysis             |
| org.osate.aadl2.errormodel.analysis.unhandledFaults                     | org.osate.aadl2.errormodel.analysis             |
| org.osate.aadl2.errormodel.analysis.fta                                 | org.osate.aadl2.errormodel.analysis             |
| org.osate.aadl2.errormodel.analysis.fta                                 | org.osate.aadl2.errormodel.faulttree.generation |

## OSATE Diagram Editor

| Command ID                                 | Package      |
| :----------------------------------------- | :----------- |
| org.osate.ge.commands.opendiagram          | org.osate.ge |
| org.osate.ge.commands.creatediagram        | org.osate.ge |
| org.osate.ge.commands.properties           | org.osate.ge |
| org.osate.ge.restoreMissingDiagramElements | org.osate.ge |
| org.osate.ge.showContentFilter             | org.osate.ge |
| org.osate.ge.hideContentFilter             | org.osate.ge |
| org.osate.ge.showAllContents               | org.osate.ge |
| org.osate.ge.showDefaultContents           | org.osate.ge |
| org.osate.ge.showElement                   | org.osate.ge |
| org.osate.ge.hideElement                   | org.osate.ge |
| org.osate.ge.hideAllContents               | org.osate.ge |
| org.osate.ge.configureDiagram              | org.osate.ge |
| org.osate.ge.showElementsInMode            | org.osate.ge |
| org.osate.ge.showConnectedElements         | org.osate.ge |
| org.osate.ge.goToAadlSource                | org.osate.ge |
| org.osate.ge.openAssociatedDiagram         | org.osate.ge |
| org.osate.ge.createNewDiagram              | org.osate.ge |
| org.osate.ge.goToTypeDiagram               | org.osate.ge |
| org.osate.ge.goToPackageDiagram            | org.osate.ge |
| org.osate.ge.instantiate                   | org.osate.ge |
| org.osate.ge.selectContainer               | org.osate.ge |
| org.osate.ge.delete                        | org.osate.ge |
| org.osate.ge.rename                        | org.osate.ge |
| org.osate.ge.saveImage                     | org.osate.ge |
| org.osate.ge.setDescendantsToAutomatic     | org.osate.ge |
| org.osate.ge.goToImplementationDiagram     | org.osate.ge |
| org.osate.ge.selectAllConnections          | org.osate.ge |
| org.osate.ge.copyDiagramElements           | org.osate.ge |

## OSATE Modeling

| Command ID                                  | Package      |
| :------------------------------------------ | :----------- |
| org.osate.ui.showInClassifierInfoView       | org.osate.ui |
| org.osate.ui.setAadlProjectProperties       | org.osate.ui |
| org.osate.ui.instantiate                    | org.osate.ui |
| org.osate.ui.reinstantiate                  | org.osate.ui |
| org.osate.ui.conversion                     | org.osate.ui |
| org.osate.ui.visualizeProjectDependencies   | org.osate.ui |
| org.osate.ui.visualizeModelUnitDependencies | org.osate.ui |

## OSATE Wizards

| Command ID                             | Package      |
| :------------------------------------- | :----------- |
| org.osate.ui.wizards.aadlProjectWizard | org.osate.ui |
| org.osate.ui.wizards.packageWizard     | org.osate.ui |
| org.osate.ui.wizards.propertySetWizard | org.osate.ui |

## Simulink Category
| Command ID                                   | Package                     |
| :------------------------------------------- | :-------------------------- |
| org.osate.importer.simulink.doImportSimulink | org.osate.importer.simulink |

## Tool

| Command ID                                            | Package      |
| :---------------------------------------------------- | :----------- |
| org.osate.ge.commands.bind                            | org.osate.ge |
| org.osate.ge.commands.createFlowImplementation        | org.osate.ge |
| org.osate.ge.commands.createEndToEndFlowSpecification | org.osate.ge |
| org.osate.ge.commands.alignLeft                       | org.osate.ge |
| org.osate.ge.commands.alignCenter                     | org.osate.ge |
| org.osate.ge.commands.alignRight                      | org.osate.ge |
| org.osate.ge.commands.alignTop                        | org.osate.ge |
| org.osate.ge.commands.alignMiddle                     | org.osate.ge |
| org.osate.ge.commands.alignBottom                     | org.osate.ge |