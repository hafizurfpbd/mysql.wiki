### # SQL to CSV Export
`sql > SELECT Fields FROM Table_Name where Condition INTO OUTFILE 'file_name.csv' FIELDS TERMINATED BY ',' ENCLOSED BY '"' LINES TERMINATED BY '\n';`

### # MySql - Convert InnoDB to MyISAM Storage Engine of Database
`sql > ALTER TABLE table_name ENGINE = MyISAM; `

### # MySql - Convert MyISAM to InnoDB Storage Engine of Database
`sql > ALTER TABLE table_name ENGINE = InnoDB;`