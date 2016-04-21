Before everything u need to sudo apt get mysql, php, apache etc.

After installing everything you need to upload your php file to var/www/html and delete the index.html file there
then u can see your page at pi's ip address.
Now upload your database to pi:

(first upload your sql file to somewhere on pi and then use the command
mysql -u root -p databasename < uploadeddatabase.sql) where root is the username.
you might need to create the database where you're uploading it to first by:
mysql -u root -p create database databasename

https://www.raspberrypi.org/forums/viewtopic.php?f=34&t=51190


If you see "table already exists" errors while uploading sql file to raspberry see this:
https://wordpress.org/support/topic/mysql-error-1050-while-importing-database

