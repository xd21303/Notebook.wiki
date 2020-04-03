psql database_name < *.dump

psql -h 127.0.0.1 -p 5432 -U postgres -d postgres < *.dump
* -h host ip
* -p port
* -U user
* -d database name