## SQL Format

If you are not confident with the SQL language, we suggest to read [this tutorial](http://www.w3schools.com/sql/default.asp) before starting.

Also remember to:

- use [UPDATE](http://www.w3schools.com/sql/sql_update.asp) in order to change the value of fields of existing rows

- use [INSERT](http://www.w3schools.com/sql/sql_insert.asp) in order to insert new rows, but be sure to avoid import errors using [DELETE](http://www.w3schools.com/sql/sql_delete.asp) before INSERT

- surround any table or field name with `quotes`, example:

`UPDATE `table_name` SET `field_I_want_to_change` = 'new value' WHERE `entry` = 10`


## Versioning

We use the good old MaNGOS-way to make sure that all the **/data/sql/updates/** files are imported in the right order, preventing from double imports or skipping files.

In order to achieve this, we use a specific **convention for file names** and we add a special **SQL Header** at the top of their content.

### File names

The format we use to name sql update files is: **YYY_MM_DD_XX.sql**

where:
- **YYYY** -> year
- **MM** -> month
- **DD** -> day
- **XX** -> an incremental number starting from 00 to uniquely identify different files of the same day

### SQL Header

The SQL Header is a special query that **must** be added at the top of the content of **every** sql update file.

The format is the following:

ALTER TABLE version_db_**database** CHANGE COLUMN  **previous-file-name**  **this-file-name**  bit;

Replacing:
- *database* with **world**, **character** or **auth**
- *previous-file-name* with the name of the latest file ( without extension )
- *this-file-name** with the name of the new file itself ( without extension )

The following is an example of the SQL Header query ( for auth database ):

`ALTER TABLE auth_db_version CHANGE COLUMN 2016_07_09_01 2016_07_10_00 bit;`