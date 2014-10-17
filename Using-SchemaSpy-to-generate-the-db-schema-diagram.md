[SchemaSpy](http://schemaspy.sourceforge.net/) is a neat tool to produce visual diagrams for most relational databases.

Here's how to use it to recreate the dokomoforms [schema relationship diagram](https://github.com/SEL-Columbia/dokomoforms/blob/master/schema/relationships.real.large.png) as needed:

1. Download the jar file from [here](http://sourceforge.net/projects/schemaspy/?source=typ_redirect) (the current version is schemaSpy_5.0.0.jar)

2. Get the [PostgreSQL JDBC driver](http://jdbc.postgresql.org/download.html) (either the JDBC3 or JDBC4 jar file is fine)

3. Run the command against an existing database. For dokomoforms, the schema (<tt>-s</tt> option) we are interested in is the <tt>public</tt> one:

   ```sh
java -jar schemaSpy_5.0.0.jar -t pgsql \
  -db doko -s public -u postgres -p [password] \
  -host localhost -o /tmp \
  -dp /path/to/JDBC/driver/postgresql-9.3-1102.jdbc3.jar
```

The above example sends all the output to the <tt>/tmp</tt> folder, but that can be changed as desired.

SchemaSpy produces several different diagrams, but the main summary diagram is in:

<tt>/tmp/diagrams/summary/relationships.real.large.png</tt>.

