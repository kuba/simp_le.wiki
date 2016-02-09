    <VirtualHost *:443>
      ServerName hostname.tld
      ServerAlias www.hostname.tld
      DocumentRoot /home/user/site/
    
      SSLCertificateFile /etc/ssl/letsencrypt/platform.vlaamswoningfonds.be/fullchain.pem
      SSLCertificateKeyFile /etc/ssl/letsencrypt/platform.vlaamswoningfonds.be/key.pem
    
      <Directory /home/user/site>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
      </Directory>
    
      <Directory />
        Options FollowSymLinks
        AllowOverride None
      </Directory>
    
    
      ErrorLog /var/log/apache2/user/production-error.log
      CustomLog /var/log/apache2/user/production-access.log combined
    
    
    </VirtualHost>
