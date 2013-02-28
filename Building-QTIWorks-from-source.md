# Requirements

You will need:

* [The Java Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html), version 6 or higher.
* [Apache Maven](http://maven.apache.org), version 3 or higher.
* [Git](http://git-scm.com/), no particular version requirements.

The instructions below assume you are on a Unixy system such as Linux or Mac OS X, using a terminal window and a reasonable shell. Things should work fine on Windows too but you may need to issue commands slightly differently.

# Getting the source code

QTIWorks uses git for version control. The [QTIWorks GitHub project page](http://github.com/davemckain/qtiworks) shows several ways of obtaining the code; the most useful is probably:

```sh
$ git clone git@github.com:davemckain/qtiworks.git
$ cd qtiworks
```

# Choose your preferred branch

The initial git clone will automatically check out the *master* branch. The key branches available are:

* **master**: this is the bleeding edge branch, which will receive working bits of new functionality first. Development releases of QTIWorks are made from this branch for feedback and testing. This branch should always build and run successfully, though there may be unexpected regressions and breakages.
* **production**: this is the most stable branch, which is used to create production releases of QTIWorks. This should always build and run successfully and be expected to be stable.

There are other (sometimes temporary) development branches used for adding new functionality over a number of commits. These branches may not always build successfully.

We recommend using the **production** branch unless you have specific needs. You can checkout this branch via:

```sh
$ git checkout production
```