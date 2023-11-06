<u>PHP open_basedir</u>
If you want to access your local minidlna-database located outside the document root of your apache2 webserver you have to set the open_basedir.

<u><b>php.ini</b></u>
Set the "open_basedir=/var/lib/minidlna" in you php.ini (/var/lib/minidlna is where the minidlna-db is located) and restart the apache2 server

<u><b>.htaccess</b></u>
If you dont have access to the php.ini, and you are <b>ALLOWED</b> to change php-settings via .htaccess file, then create in your minidlna-webdirectory (accessable over the web) a file called
".htaccess" ( the point a the beginning is no fail!!!)

try one of those lines:
php_admin_value open_basedir /var/lib/minidlna
or
php_value open_basedir /var/lib/minidlna

This may help