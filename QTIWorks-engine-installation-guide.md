**UNDER CONSTRUCTION**

Below is stuff pasted for later assembly into something coherent...

Now create a user and database for the QTIWorks Engine. We'll use the name ``qtiworks`` for both.
```
$ createuser -DPRS qtiworks
$ createdb -O qtiworks qtiworks
```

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
local   all         yourLoginName                     ident
local   all         postgres                          ident

host    qtiworks    qtiworks    127.0.0.1/32          md5
local   qtiworks    qtiworks                          trust
```
The first 2 entries let you and the ``postgres`` user access all local database without requiring a password by just typing ``psql <databaseName>`` in your shell.

Now reload PostgreSQL:
```
root# service postgresql reload
```



