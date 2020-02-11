# Introduction

For OSATE plupins use semantic versioning following mostly the [versioning scheme used in eclipse](https://wiki.eclipse.org/Version_Numbering). This is necessary to manage version compatibility between additional features developed at the SEI and elsewhere and specific OSATE versions. Also, when installing an additional feature p2 can pick compatible versions of additional plugins from an update site.

The are two tools that support API versioning: Eclipse PDE API Tools and Oomph Version Management.

# API Tools

## Installation

API tools are included in the Eclipse Plugin-in Development Environment, which is installed when setting up a development environment using the Eclipse installer. The API tools compare the projects on the workspace with an "API Baseline." For OSATE this baseline is given by a target file, which points to the features and plugins of the previous OSATE version. The API tools recognize API changes the require changes to plugin and feature versions. Error markers indicate the necessary changes, and quick fixes are provided to make the changes.

## Setup

The API baseline is set up by Oomph in the new _OSATE API Baseline_ setup task. The baseline must be updated whenever the target file `osate.target` in project `org.osate.build.target` changes. This can be done by running setup tasks manually (`Help` -> `Perform Setup Tasks`), and it should happen automatically after a restart of the development Eclipse.

You can check the baseline in the preferences under `Plug-in Development` -> `API Baselines`.

API tools must be enabled for each new project. To enable them right click on the project in the project explorer or package explorer. In the context menu select `Plug-in Tools` -> `API Tools Setup...`. This adds the API nature and API analysis builder to the project configuration.

Functionality of the API tools is documented in the Eclipse help text. There's also a [video of a recent talk](https://youtu.be/MnJHETbPdoA) available.

## Use with maven

API tools are not yet enabled for the maven build.

see recent new and noteworthy for how to do this

# Oomph Version Management

## Installation

not yet part of setup file

## Setup

# Releases

what's to be done after an osate release to prepare for the next release

# Miscellaneous

Maven dependencies in `org.osate.build.coverage.report` must be updated when the version of a plugin project changes.

1. List necessary updates
   ```
   mvn versions:display-dependency-updates -pl :org.osate.build.coverage.report -DallowSnapshots=true
   ```
1. Perform updates (creates a backup file `pom.xml.versionsBackup`)
   ```
   mvn versions:use-latest-versions -pl :org.osate.build.coverage.report -DallowSnapshots=true
   ```
1. Commit change (deletes backup file)
   ```
   mvn versions:commit -pl :org.osate.build.coverage.report 
   ```

# References

1. [Eclipse Version Numbering](https://wiki.eclipse.org/Version_Numbering)
1. [Oomph Forum Thread](https://www.eclipse.org/forums/index.php?t=msg&th=1100576&goto=1814790&#msg_1814790)
1. [Talk: Evolve Java APIs and keep them compatible using API Tools](https://youtu.be/MnJHETbPdoA)