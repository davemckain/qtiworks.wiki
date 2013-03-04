## 0. Requirements

You will need:

* [The Java Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html), version 6 or higher.
* [Apache Maven](http://maven.apache.org), version 3 or higher.
* [Git](http://git-scm.com/), no particular version requirements.

If you are interested in the MathAssess extensions then you will also want to install:

* [Maxima](http://maxima.sourceforge.net/), version 5.20.0 or higher.

The full QTIWorks project (including the MathAssess extensions) will still build even if you haven't installed Maxima, but the unit tests that require Maxima won't be run and will issue warning messages.

The instructions below assume you are on a Unixy system such as Linux or Mac OS X, using a terminal window and a reasonable shell. Things should work fine on Windows too but you may need to issue commands slightly differently.

## 1. Get the source code

QTIWorks uses git for version control. The [QTIWorks GitHub project page](http://github.com/davemckain/qtiworks) shows several ways of obtaining the code; the most useful is probably:

```
$ git clone git@github.com:davemckain/qtiworks.git
$ cd qtiworks
```

## 2. Choose your preferred branch

The initial git clone will automatically check out the **master** branch. The key branches available are:

* **master**: this is the bleeding edge branch, which will receive working bits of new functionality first. Development releases of QTIWorks are made from this branch for feedback and testing. This branch should always build and run successfully, though there may be unexpected regressions and breakages so it's probably best used for evaluating and enhancing QTIWorks.
* **production**: this is the most stable branch, which is used to create production releases of QTIWorks. This should always build and run successfully and be expected to be stable. This is your safest best if you want to use QTIWorks for "real" assessment.

There are other (sometimes temporary) development branches used for adding new functionality over a number of commits. These branches may not always build successfully. You can find out what is kicking around at any given time via ``git branch``.

We recommend using the **production** branch unless you have specific needs. You can checkout this branch via:

```
$ git checkout production
```

## 3. Build the project

QTIWorks is built using the Maven build management tool. To build QTIWorks, simply issue:

```
$ mvn install
```

Maven should work its way through the various modules within the QTIWorks project, building each one in turn. This may take several minutes at first, so please be patient.

*Note*: Maven will download lots of dependencies and plugins the first time you build the project, so please be extra patient the first time. (You therefore need an internet connection at this point; later on you'll be able to build while offline.)

If everything goes successfully, Maven should eventually finish cleanly and report **BUILD SUCCESS**.

## 4. Key build outputs

Maven will build a number of WAR and JAR files and store them in various locations under the project tree. (It will also "install" the outputs of the build process in the local repository it maintains in your home directory so that the outputs can be used by other software code you might building.) The outputs ones you're most likely interested in are:

* **QTIWorks Engine Web Application**: You will find this under ``qtiworks-engine/target/qtiworks-engine-VERSION.war``.
* **JQTI+**: If you want to develop using the JQTI+ JAR, you probably want to be using Maven or something similar that can handle Maven-style dependency management. But if not, you can always grab the built JAR under ``qtiworks-jqtiplus/target/qtiworks-jqtiplus-VERSION.jar`` and use as you see fit.

