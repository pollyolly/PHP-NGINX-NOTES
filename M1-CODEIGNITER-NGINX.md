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
#CI_ENVIRONMENT = production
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
### Sample .env
```
CI_ENVIRONMENT = development

app.baseURL = 'http://localhost:8811/'

database.default.hostname = localhost
database.default.database = codeigniter_login
database.default.username = root
database.default.password = v68qwiX7Ft!d
database.default.DBDriver = MySQLi
database.default.DBPrefix =
database.default.port = 3306

encryption.key =

session.driver = 'CodeIgniter\Session\Handlers\FileHandler'
session.savePath = null

logger.threshold = 4
```
### Sample Demo
app/Controllers/Demo.php
```
<?php

namespace App\Controllers;

class Demo extends BaseController
{
    public function index(): string
    {   
        return view('demo');
    }   
}
```
app/Views/demo.php
```
<html>
<head>
    <title>Demo</title>
</head>
<body>
<?php

echo "<p>Demo Page</p>";

?>
</body>
</html>
```
app/Config/Routes.php
```
<?php

use CodeIgniter\Router\RouteCollection;

/** @var RouteCollection $routes */
$routes->get('/', 'Home::index');
$routes->get('/demo', 'Demo::index');
```
Call in URL
```
http://localhost:8811/demo
```
