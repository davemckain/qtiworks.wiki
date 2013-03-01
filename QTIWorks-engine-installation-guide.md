## 1. Requirements

To run and administer the QTIWorks Engine web application, you will need:

* [The Java Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html), version 6 or higher.
* A Java web (servlet) container that supports the Servlet 2.5 Specification, such as [Tomcat](http://tomcat.apache.org/) version 6 or higher, or [Jetty](http://jetty.codehaus.org/jetty/) version 6 or higher.
* Access to a relational database. We have tested [PostgreSQL](http://www.postgresql.org/) and [MySQL](http://www.mysql.com/), but other popular databases should work fine, especially those listed under (SQL Dialects)[http://docs.jboss.org/hibernate/orm/4.1/manual/en-US/html/ch03.html#configuration-optional-dialects] in the documentation for the Hibernate database abstraction library.

If you want to support the MathAssess QTI extensions then you will also need to install:

* [Maxima](http://maxima.sourceforge.net/), version 5.20.0 or higher.




**UNDER CONSTRUCTION**

Below is stuff pasted for later assembly into something coherent...

### Database setup (PostgreSQL)

Now create a user and database for the QTIWorks Engine. We'll use the name ``qtiworks`` for both. Assuming you have set PostgreSQL up to allow you to connect without a password, you can do this from the shell with the following commands:
```
$ createuser -DPRS qtiworks
$ createdb -O qtiworks qtiworks
```
You will be asked to choose a password for the ``qtiworks`` user. Remember this as you'll need it later.

You now need to edit the PostgreSQL access control file (probably ``/var/lib/pgsql/data/pg_hba.conf``) to let this new user connect to the database. Add the following line:
```
# TYPE  DATABASE    USER        CIDR-ADDRESS          METHOD
host    qtiworks    qtiworks    127.0.0.1/32           md5
```
Then tell PostgreSQL to reload itself using:
```
root# service postgresql reload
```
Next check that the new user can really connect to the new database by running:
```
$ psql -U qtiworks -h 127.0.0.1 qtiworks
```
You should be prompted for you password, and will then find yourself with the PostgreSQL client command prompt afterwards. Press CTRL+D to exit.

## Appendix: Basic local PostgreSQL installation on RHEL6

```
root# yum install postgresql-server postgresql
root# service postgresql initdb
root# service postgresql start 
```
I suggest now creating a PostgreSQL super-user role that corresponds to the Unix account name that you normally use:
```
root# su - postgres
postgres# createuser -s <yourLoginName>
```
You should now edit the PostgreSQL access control file ``/var/lib/pgsql/data/pg_hba.conf`` as follows. Replace the last few lines with the following:
```
# TYPE  DATABASE    USER        CIDR-ADDRESS          METHOD
local   all         <login>                           ident
local   all         postgres                          ident

host    qtiworks    qtiworks    127.0.0.1/32          md5
local   qtiworks    qtiworks                          trust
```
Replace ``<login>`` with your Unix account name. These entries let you (and the ``postgres`` user) access all local database without requiring a password by just typing ``psql <databaseName>`` in your shell.

Finally reload PostgreSQL:
```
root# service postgresql reload
```