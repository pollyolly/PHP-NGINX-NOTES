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

        #file upload
        client_max_body_size 10M;
        client_body_buffer_size 10M;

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

#Comment this for session to work
#session.driver = 'CodeIgniter\Session\Handlers\FileHandler'
#session.savePath = null

logger.threshold = 4
```
### Sample Demo
app/Controllers/Demo.php
```
<?php

namespace App\Controllers;

use App\Models\DemoModel;

class Demo extends BaseController
{
    public function index(): string
    {   
        $model = new DemoModel();
        $members = $model->getMembers();
        $data = array(
            'members' => $members
        );  
        return view('demo', $data);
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
<ul>
<?php
//echo "<p>Demo Page</p>";
foreach($members as $data):
?>
<li><?php echo $data['first_name']; ?></li>
<?php endforeach; ?>
</ul>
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
app/Models/DemoModel.php
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class DemoModel extends Model
{
    public $table = 'members';
    public $primaryKey = 'id';
    public function getMembers(){
        return $this->select('first_name,last_name,date_membership')
              //->where('membership_status','1')
              ->findAll();
    }   
}
```
### To use Database to store Session
```
#Create table session
CREATE TABLE IF NOT EXISTS `ci_session` (
    `id` varchar(128) NOT NULL,
    `ip_address` varchar(45) NOT NULL,
    `timestamp` timestamp DEFAULT CURRENT_TIMESTAMP NOT NULL,
    `data` blob NOT NULL,
    KEY `ci_sessions_timestamp` (`timestamp`)
);
```
app/Config/Session.php
```
<?php

namespace Config;

use CodeIgniter\Config\BaseConfig;
use CodeIgniter\Session\Handlers\BaseHandler;
use CodeIgniter\Session\Handlers\DatabaseHandler;

class Session extends BaseConfig
{
    // Change the driver to DatabaseHandler
    public string $driver = DatabaseHandler::class;

    // Set the savePath to your table name
    public string $savePath = 'ci_session'; //Required no 's'

    // Optional: app/Config/Database.php if not using 'default'
    public ?string $DBGroup = null;
}
```
Call in URL
```
http://localhost:8811/demo
```
### Good Tutorial
https://youtu.be/xO-vTpc-VJM?si=WuSxbzWnPRnEzVGf&t=2768
