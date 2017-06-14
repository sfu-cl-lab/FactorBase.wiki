# Tasks
* Drop the `MULT` column for all CP tables in  `databaseName_BN` database by following queries:
 `SHOW TABLES FROM databaseName_BN  LIKE '%_CP' ; `
 For each such table:
 `SHOW COLUMNS FROM tableName WHERE Field ='MULT';` to check if this column exists or not
 If yes, then execute
 `ALTER TABLE tableName DROP COLUMN 'MULT';`

