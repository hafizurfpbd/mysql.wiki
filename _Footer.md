### # SQL to CSV Export
`sql > SELECT Fields FROM Table_Name where Condition INTO OUTFILE 'file_name.csv' FIELDS TERMINATED BY ',' ENCLOSED BY '"' LINES TERMINATED BY '\n';`

### # MySql - Convert InnoDB to MyISAM Storage Engine
`sql > ALTER TABLE table_name ENGINE = MyISAM; `

### # MySql - Convert MyISAM to InnoDB Storage Engine
`sql > ALTER TABLE table_name ENGINE = InnoDB;`

### # MySql - Database Export Command 
`sql> mysqldump -u User_Name -p DB_Name > export.sql`

### # MySql - Database Import Command 
`sql> mysql -u User_Name -p DB_Name < file.sql`