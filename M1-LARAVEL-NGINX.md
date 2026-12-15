### Tutorial Here
https://medium.com/@johnmark_76235/laravel-tutorial-074cac372139?sharedUserId=johnmark_76235

### Run initially the local server (in Macbook)
This is what we will use to developed Laravel using Macbook then only run NGINX after development.
```bash
$php artisan serve
#This will help us initially setup the Laravel Installation
#Prevent tempnam(); exception in Macbook
#Prevent permission issues
```
### Do not use Whitespace when naming Laravel App in .env
```
/var/www/project-folder/.env
Note: APP_NAME=”Inventory App”. The app name should not have whitespace APP_NAME=”InventoryApp”.
```
### NGINX
```nginx
server {
    listen 80; 
    server_name localhost 127.0.0.1;
    root /opt/homebrew/var/www/laravel_membership/public;
    #index index.php index.html index.htm;
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options "nosniff";
    index index.html index.htm index.php;
    charset utf-8;
    access_log /opt/homebrew/var/log/nginx/default_access.log;
    error_log  /opt/homebrew/var/log/nginx/default_error.log debug;

    #file upload
    client_max_body_size 10M;
    client_body_buffer_size 10M;

    #secure php file
    location / { 
            try_files $uri $uri/ /index.php?$query_string;
    }   
    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }
    error_page 404 /index.php;
    location ~ \.php$ {
        #NOTE: You should have "cgi.fix_pathinfo = 0;" in php.ini
        try_files $uri = 404;
        include fastcgi_params;
        fastcgi_intercept_errors on; 
        #/opt/homebrew/etc/php/8.2/php-fpm.d/www.conf
        fastcgi_pass 127.0.0.1:9000; #Hombrew php-fpm
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }   
    location ~ /\.(?!well-known).* {
        deny all;
    }   
}
```
