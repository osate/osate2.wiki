# Introduction

semantic versions
follow eclipse pattern

# API Tools

## Installation

built into PDE, included in setup file

## Setup

needs target platform to compare against
enable for each project

## Use with maven

see recent new and noteworthy

# Oomph Version Management

## Installation

not yet part of setup file

## Setup

# Releases

what's to be done after an osate release to prepare for the next release

# Miscellaneous

Maven dependencies in org.osate.build.coverage.report must be updated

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