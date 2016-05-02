## TiMi
TiMi - Clean Miskolc mobile and web application, to be used as a public failure reporting system, enables citizens to report local problems such as illegal trash dumping, non-working street lights, broken tiles on sidewalks and illegal advertising boards.

## Requirements

Apache 2.x + (with mod_mysql, mod_xml, mod_zlib, mod_rewrite and mod_mcrypt)
PHP minimum 5.3.10+ (recommended 5.5+)
MySQL (InnoDB support required) minimum 5.1+
unzip
git
TiMi is a Drupal based application The purpose of this repository is to automate the process of latest Drupal installation that contains the TiMi application source files

## Installation/Configuration

Git clone the application source files on an Apache server
Create /var/www/html/tmp dirrectory to fix error messages and give www-data permissions
Create the mysql database
Upload the database backup (db_vive_bk.sql.zip) to a MySQL database server
Modify the file in /sites/default/settings.php to select the database credentials
Mount GlusterFS Volume for municipalityx
Clean volume
Move initial contents of /var/www/html/vive/sites/ to the new virtual volume
Remove sites folder (/var/www/html/vive/sites/)
Create symbolic link
Enter to the site as administrator. User: admin Password: ariadnasi
There are more users in the site. Yo must not delete the following: manager (password: manager) citizen (password: citizen) This one is for testing purpose, so when the site goes to production, should be deleted

Of course, the passwords must be changed to most difficult ones.

Go to "Configuration > Regional and language > Translate interface > Translate.
Open another tab whith the same user and look for all the texts in English on the search bar from the "Translate" window. Translate all the terms to Greek. There are many of them not translated (even into Spanish) because they are not shown to the user.


