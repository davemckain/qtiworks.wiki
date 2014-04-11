## Overview

Basic management and administration of a QTIWorks Engine installation is done on the command line via the ``qtiworks-engine-manager.jar``.

**TODO:** A volunteer is welcome to add system administration functionality to the webapp!

## Using the Engine Manager

You will need access to your ``qtiworks-deployment.properties`` file and the ``qtiworks-engine-manager.jar`` file. The former is created when you install the QTIWorks Engine webapp; the latter is included in the QTIWorks download, or created when you build the system from source.

* The simplest way to invoke the manager is to copy (or link) your ``qtiworks-deployment.properties`` file into your current directory, and then run:
```bash
java -jar qtiworks-engine-manager-VERSION.jar <action> <arguments>
```
* Alternatively, you can pass the path to your ``qtiworks-deployment.properties`` if it lives somewhere else via:
```bash
java -jar qtiworks-engine-manager-VERSION.jar -config /path/to/qtiworks-deployment.properties <action> <arguments>
```
* The ``<action>`` parameter specifies the action you would like the manager to perform for you. If you don't specify anything, you'll get a summary of the various options available.
* The ``<arguments>`` parameter specifies any additional information required by the action. If you miss these out, you'll get told what information is required.