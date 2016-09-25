Design tbl sensors

| Col | info | data |
| --- | ---- | ---- |
| id | id for row |
| type | type of sensor | onewireonboardds18b20 |
| tag | | (romeid) |



Sql design code:

`     
CREATE TABLE 'tblsensors' 
(
	'id'	INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
	'type'	TEXT NOT NULL,
	'tag'	TEXT NOT NULL,
	'name'	TEXT,
	'info'	TEXT,
	'enable'	INTEGER NOT NULL DEFAULT 0,
	'isworking'	INTEGER NOT NULL DEFAULT 0,
	'collectvaluetime'	INTEGER NOT NULL DEFAULT 0,
	'saverealtimetodatabase'	INTEGER NOT NULL DEFAULT 0,
	'savehistorytodatabase'	INTEGER NOT NULL DEFAULT 0,
	'sensorvalue1'	REAL,
	'sensorvalue2'	REAL
); 
     `