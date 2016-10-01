# Download

[PREM is available for download from Github.](https://github.com/arv187/PREM-Podium-race-E-manager/archive/master.zip)

#Installation

How to install paddock:

- Create and configure config.php (see config.php.dist)
- Import mysql_structure.sql to a mysql database
- Make sure config.php points to the right database

# FAQ
What do I need before installing PREM?

You'll need a webserver with PHP 5 or better and a MySQL server. You'll need to rename config.php.dist to config.php and you should edit the variables inside it.

The layout/style looks weird, what's wrong?

You need to rename style.css.dist to style.css. If you still think it's ugly, then change the stylesheet a bit ;).
I'm getting all kinds of MySQL errors, what's wrong?

Did you change the variables in config.php? Also, did you import the mysql_structure.sql file into the MySQL server? You can do that with this command:

mysql -u <username> -p <database> < mysql_structure.sql

You could also paste the file into an SQL box in phpmyadmin.

What is the admin password?

You need to add a record to the user table.
The password should be SHA1 hashed. This SQL statement will add the user admin with the password admin:

INSERT INTO `user` (`name`, `passwd`, `active`)

VALUES ('admin', 'd033e22ae348aeb5660fc2140aec35850c4da997', 1);


# Original Paddock instructions, 
which was originally created for the Dutch Racing League, is management software for races and race leagues, either in games or in real life. It can be used to create overviews of race results.
Features

    -Show results of races per season
    -Drivers are assigned to a team and teams are assigned to a division
    -Support for different rulesets (points per finishing position/qualifying position/fastest lap)
    -Import results from rFactor and LFSPoints XML files

# Download

[Paddock is available for download from SourceForge.](http://sourceforge.net/projects/paddock/files/)
The latest development version can be obtained from the subversion repository:

[Git](http://git.demontpx.com/paddock.git)

[GitList](http://gitlist.demontpx.com/paddock.git/)

#Installation
If you get problems installing paddock, please go to http://sourceforge.net/projects/paddock/ and ask for help on the help forum.

http://paddock.sourceforge.net/
http://demontpx.com/
bert@demontpx.com
(C) Copyright 2007 Bert Hekman.

# FAQ
What do I need before installing Paddock?

You'll need a webserver with PHP 5 or better and a MySQL server. You'll need to rename config.php.dist to config.php and you should edit the variables inside it.

The layout/style looks weird, what's wrong?

You need to rename style.css.dist to style.css. If you still think it's ugly, then change the stylesheet a bit ;).
I'm getting all kinds of MySQL errors, what's wrong?

Did you change the variables in config.php? Also, did you import the mysql_structure.sql file into the MySQL server? You can do that with this command:

mysql -u <username> -p <database> < mysql_structure.sql

You could also paste the file into an SQL box in phpmyadmin.

What is the admin password?

You need to add a record to the user table.
The password should be SHA1 hashed. This SQL statement will add the user admin with the password admin:

INSERT INTO `user` (`name`, `passwd`, `active`)

VALUES ('admin', 'd033e22ae348aeb5660fc2140aec35850c4da997', 1);