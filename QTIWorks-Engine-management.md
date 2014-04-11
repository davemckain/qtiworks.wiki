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

## Available Actions

### ``bootstrap``

This (re)bootstraps the QTIWorks database and file store. Use this during initial installation, as described in [[QTIWorks Engine installation guide]]. This action can also be used to wipe and delete your existing data.

**DANGER!** This will delete all existing data stored by your QTIWorks, so be careful!

### ``importUsers <userFile.csv>``

This creates accounts for _system instructor_ users. This is only useful if you are not using QTIWorks with an LTI tool consumer. The users to import should be a CSV file as follows:

```csv
loginName,firstName,lastName,emailAddress,password
...
```

### ``editUserPassword <loginName> <password>``

This changes the password of an existing _system instructor_ user with the given ``loginName``.

### ``resetUsers <loginNameOrUid> ...``

This resets the accounts for the given users by deleting all data associated with them. Pass a list of loginNames and/or internal UIDs (which you can find in the database).

### ``deleteUsers <loginNameOrUid> ...``

This delete users from the system, plus all data associated with them. Pass a list of loginNames and/or internal UIDs (which you can find in the database).

### ``importSamples``

This (re)imports the bundled sample assessments into the system. Use this only if you want to showcase the public samples to visitors. Any existing sample assessments will be deleted, as will any data associated with them.

### ``updateSamples``

This is similar to importSamples, except that it is less destructive about existing data. Again, you will only want this if you are showcasing public samples.