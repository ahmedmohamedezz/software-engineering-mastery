# DB Maintainence

- let's talk about some of the things, you as a DBA (and sometimes developers) will need to do on a production/development environments

- we will talk about
  - backup & restore
  - modifying tables
  - re-organizing data & indexes
  - building scripts for production implementation

## Backup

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

### Notes on Backups

- you need to schedule your backups to occur when you have _the least amount of traffic_ on your web site. Performing a backup of your database may briefly **lock
out transactions** against tables that are being backed up as weil as cause performance to be degraded while the backup is being performed

- in a production environment, you want the maximum recoverability available, so it is a good idea to maintain a complete backup of your database and incremental backups of your transaction logs.
  - this will ensure that you can recover to any point in time, back to the last transaction log backup

## Restore

- TODO
