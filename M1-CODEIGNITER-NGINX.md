### Running Local Development
```
$php spark serve --port 8899
```
### Change Writable Permission
Fix 500 Server Internal Error
```
$chmod -R 777 writable
```
### Unable to call views and controllers
In .env change the CI_ENVIRONMENT to development
```
#CI_ENVIRONMENT = development
CI_ENVIRONMENT = development
```
### Nginx Config
http://localhost:8811/
```
server {
        listen 8811;
        server_name localhost 127.0.0.1;
        root /opt/homebrew/var/www/codeigniter_login/public;
        #index index.php index.html index.htm;
        index index.php;

        access_log /opt/homebrew/var/log/nginx/default_access.log;
        error_log  /opt/homebrew/var/log/nginx/default_error.log debug;

        #secure php file
        location / {
          try_files $uri $uri/ /index.php$is_args$args;
        }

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
        
        location ~ /\. {
                deny all;
        }
}
```
