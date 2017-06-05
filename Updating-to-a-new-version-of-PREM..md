# Updating to a new version of PREM.

1. Go to your phpmyadmin option in your hosting server and connect to your prem database.
2. **Export your current data** to *.sql file (**backup**) Mode: Fast, Format: SQL
![](http://i.imgur.com/lWJsVLu.jpg)

3. Delete prem database.
![](http://i.imgur.com/JaDtRIg.jpg)

4. Import mysql_structure.sql from PREM main root downloaded zip.
![](http://i.imgur.com/oz7tQ2X.jpg)

5. Import your backup (your saved database previously exported)