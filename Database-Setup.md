### MySQL client tool

In order to set up your database, you can use whatever MySQL client you like. Some examples are [HeidiSQL](http://www.heidisql.com/download.php), [SequelPro](http://www.sequelpro.com/) and [phpMyAdmin](https://www.phpmyadmin.net/).

We will assume that you already know how to perform the basic tasks like creating a new database, selecting a database and importing a SQL dump file. If you don't, don't worry: it's very easy and you will find a lot of guides on Google, whatever MySQL client tool you're using.

### Creating the databases

Create three empty databases:

- `world`
- `characters`
- `auth`

if, for some reasons, you decide to name them differently, remember to edit your `authserver.conf` and `worldserver.conf` accordingly.
### Use the AzerothCore Database Assembler

Move to `azerothcore/apps/db_assembler/`.

run the `db_assembler.sh` script:

`bash ./db_assembler.sh`

it will generate the databases under the `/env/dist/sql` directory of your azerothcore sources directory.

**Note:** The database assembler (and probably all our bash scripts) does not support empty spaces in your directory's path.

### Import the SQL dumps
 
Using your MySQL client tool, import all generated mysql files in this order:

base -> updates -> custom ( if any )

### Configure your auth.realmlist table

In the `auth` database, you must fill the `realmlist` table with your connection info.
It must corresponds with your configuration file (for realmid, flag and realmzone).

	Address: 127.0.0.1 OR <Your LOCAL NETWORK ip>  OR <Your PUBLIC NETWORK ip>
	Port :	worldserver port

