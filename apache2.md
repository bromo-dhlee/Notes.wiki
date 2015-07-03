# virtual host config file
sudo vi /etc/apache2/sites-available/xxxx.conf

Listen 80

<VirtualHost *:80> 

     ServerAdmin webmaster@example.net     

     ServerName example.net

     ServerAlias www.example.net

     DocumentRoot /var/www/example.net/public_html/

     ErrorLog /var/www/example.net/logs/error.log 

     CustomLog /var/www/example.net/logs/access.log combined

</VirtualHost>


