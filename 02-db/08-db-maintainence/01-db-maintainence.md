# DB Maintainence

- let's talk about some of the things, you as a DBA (and sometimes developers) will need to do on a production/development environments

- we will talk about
  - backup & restore
  - modifying tables
  - re-organizing data & indexes
  - building scripts for production implementation

## Backup and Restore

### Backup

- why do we need it ? it let's you recover from
  - a catastrophic HW/SW failure
  - mistakes made in the development cycle

- what can happen in dev. that requires you to restore a DB ?
  - delete statement without where
  - key lines are forget in code
  - db dropped by mistake

- Most RDBMSs contain two physical files associated with a database:

1. `data file`: contains the actual database objects such as tables, constraints, views, and
stored procedures

2. `log flle` (or journal): contains transactions that have been performed against the
database such as inserts, updates, and deletes

### Simple vs Full Recovery Model

- a **simple recovery model** lets you restore your DB to the point of your _last backup_. While **full recovery model** do an extra step after restoring your last backup, you also recover to any given time of your _last transaction log backup_ (apply some of the trx made after the last backup)

### Backup Types

- `Full`: capture the entire DB. the slowest (and largest) to apply, but the fastest to store

- `Differetial`: capture the data changed since the last full backup. requires (1 Full + 1 Diff) to restore

- `Incremental`: capture the data changed since the last **ANY** backup.

- `Transaction Log`: logged operations since the last log backup

#### Notes on Backups

- you need to schedule your backups to occur when you have _the least amount of traffic_ on your web site. Performing a backup of your database may briefly **lock
out transactions** against tables that are being backed up as weil as cause performance to be degraded while the backup is being performed

- in a production environment, you want the maximum recoverability available, so it is a good idea to maintain a complete backup of your database and incremental backups of your transaction logs.
  - this will ensure that you can recover to any point in time, back to the last transaction log backup

### Restore

- it is a good idea to maintain a **complete backup** of your database and **incremental backups** of your transaction Iogs

- any restore model will start by restoring the last full/complete backup

- the following is the most basic syntax of restore

```sql
RESTORE DATABASE | LOG database_name
FROM DISK = path_and_filename
WITH NORECOVERY | RECOVERY 
```

- use `DATABASE | LOG` based on what you're restoring

- `NORECOVERY | RECOVERY` determines the DB state after the restore, recovery leaves the DB in a ready (for queries & connections) state, it rolls back any uncommitted trx in logs. while no-recovery keeps uncommitted trx (they maybe closed in sub-sequent log files), and leaves the DB in recovering state (DB is in-available)

## Modifying Tables

> first of all, why don't we use GUI for running ALTER, or other DB commands ? having the commands history (record), you can re-apply the changes to other instances

- let's start with this table

```sql
CREATE TABLE TestTable
(
    TableKey INTEGER NOT NULL,
    SerialNum VARCHAR(30) NOT NULL,
    Assigned CHAR(1) NOT NULL,
    Notes VARCHAR(1000) NULL,
    PRIMARY KEY (TableKey) 
)

-- add the following data
INSERT INTO TestTable (TableKey,SerialNUm,Assigned,Notes)
    VALUES(l000,'12345','0',NULL);

INSERT INTO TestTable (TableKey,SerialNUm,Assigned,Notes)
    VALUES(1001,'89654','1','Assigned on 28/9/2002');

INSERT INTO TestTable (TableKey,SerialNUm,Assigned,Notes)
    VALUES(l002,'741263985741','1','Nothing new to report');

INSERT INTO TestTable (TableKey,SerialNum,Assigned,Notes)
    VALUES(l003,'9632100145','0',NULL);

INSERT INTO TestTable (TableKey,SerialNum,Assigned,Notes)
    VALUES(1004,'852369741202587','0','Unassigned on 28/9/2002');
```

### Changing Columns

- let us status first that the constraints listed below are basic constraints on changing a column in a table:
  - columns that are used in primary or foreign key constraints cannot be changed
  - columns used in other constraints such as one that sets a default value cannot be changed

- the basic syntax is

```sql
-- notice that the data-type and nullability are not optional, you must write them even if you're changing just one of them
ALTER TABLE *table_name*
ALTER COLUMN *column_name*
    new_data_type NULL | NOT NULL

-- examples

-- change NULLability
ALTER TABLE TestTable
ALTER COLUMN Assigned CHAR(1) NULL  -- now accepts, null

-- change length
ALTER TABLE TestTable
ALTER COLUMN Notes VARCHAR(2000) NULL  -- 2000 instead of 1000

-- change data-type to similar one
ALTER TABLE TestTable
ALTER COLUMN Notes TEXT NULL

-- change data-type to similar one
ALTER TABLE TestTable
ALTER COLUMN Notes BIT NULL
```

> note that you'll get a warning when changing a column with NULLs to be NOT NULL. the query won't work

- you may need to alter the type using a condition, or add a new columns, set the values, then drop the old one

### Adding and Dropping Columns

- basic syntax for adding

```sql
ALTER TABLE *table_name*
ADD *column_name* data_type NULL | NOT NULL
DEFAULT constant_expression WITH VALUES
```

- examples

```sql
ALTER TABLE TestTable
ADD
  Model VARCHAR(30) NULL,
  Price SMALLMONEY NOT NULL
DEFAULT 0.00 WITH VALUES

-- add value only for existing rows (NULL + DEFAULT)
ALTER TABLE TestTable
ADD DateAquired DATETIME NULL
DEFAULT GETDATE() 
```

- basic syntax for dropping

```sql
ALTER TABLE *table_name*
DROP CONSTRAINT *constraint_name*
COLUMN *column_name*

-- example
ALTER TABLE TestTable
DROP CONSTRAINT DF_TestTable_ DateA_ 08EA5793,
COLUMN DateAquired;
```

> the drop constraint part could be removed if the columns has no constraints, and if it has, check that DBMS drops them automatically, or not

### Indices Maintainence

#### Creating Indices

- basic syntax

```sql
-- TODO, see postgresql syntax
```

> in any write operation (insert/update/delete), the DBMS has to update the corresponding indexes

#### Reorganizing Data and Indices

- as you insert, update, or delete data. your indices have to re-organized, and that may cause fragmentation which can cause performance degredation

- so, as your tables get larger, you need to re-organize them

- this may happen through:
  - rebuilding them (drop & create)

```sql
DROP INDEX TestTable.IX_PrimaryKey_TableKey

CREATE UNIQUE CLUSTERED INDEX IX_PrimaryKey_TableKey
ON TestTable (TableKey)


-- or in one statement
-- the index name must the same & index must not be corrupted
CREATE UNIQUE CLUSTERED INDEX IX_PrimaryKey_TableKey
ON TestTable (TableKey)
WITH DROP_EXISTING
```

> one important thing to know is while creating an index on a table, this **table is locked**

- it is sometimes more efficient to first drop the index, insert the data and then recreate the index on the table

- The reason behind this is that every time you insert a row of data, the appropriate index key is inserted into the index.

- Dropping the index first allows for faster loading of the table; creating the index after the load completes then ensures that your index is not fragmented

- You should also reorganize your non-clustered indexes after reorganizing a clustered index, so that
the non-clustered indexes can pick up the new clustering keys created by the clustered index.

## Readings

- index scan vs. index seek
