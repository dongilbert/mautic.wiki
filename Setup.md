# Setup the Development Environment

This is a quick "how-to" get Mautic up and running for development purposes.

###Setup SSH Keys
Follow https://confluence.atlassian.com/display/BITBUCKET/Set+up+SSH+for+Git

###Checkout Mautic

```
#!bash

git clone https://YOURUSERNAME@bitbucket.org:allyde/mautic.git
```

###CD into the root folder

```
#!bash

cd /Users/myuser/Sites/mautic/
```

###Create your database for Mautic.

###Create and fill in local.php file in app/config

```
#!bash

pico app/config/local.php
```
Each bundle has its default parameters defined in its respective Resources/config/parameters.php file in order to prevent app crashes when a variable doesn't exist.  To customize for the local environment (such as database details), copy those values to the $parameters array in app/config/local.php and fill in the appropriate values.

For example:
```
#!php

<?php
$parameters = array(
    "api_enabled"           => true, 
    "db_driver"             => "pdo_mysql",
    "db_host"               => "localhost",
    "db_port"               => null,
    "db_name"               => "your_db_name",
    "db_user"               => "your_username",
    "db_password"           => "your_password",
    "db_table_prefix"       => "mautic_",
    "secret"                => "t0p5ecr3t!!!*&^",
    "default_pagelimit"     => 10
);

```

###Install composer.

```
#!bash

curl -s https://getcomposer.org/installer | php
```
###Install vendors.

```
#!bash

php composer.phar install
```

###Install database

###Run the following command to setup your database populate some data (admin user = admin/mautic)

```
#!bash
php app/console mautic:install:data
```

###Assets.
Assets are stored in each bundle's Assets folder.  While in dev mode, *.css and *.js in app/bundles/*Bundle/Assets/css and js respectively will automatically be loaded.  While in prod, Mautic will look for js/app.js, js/libraries.js, css/app.css and css/libraries.css in the webroot/assets folder.  If they do not exist, it will auto-combine the files from the *Bundle directories into those files. 

For the core css and the library css (bootstrap, etc), Mautic has less files and thus you need to compile them into css before the system will recognize and load the css files.

###Browse to http://your_host_and_path/index_dev.php

##General development notes for the application
1. The application is broken up into "bundles" located in app/bundles/.  CoreBundle is kind of the "framework" while the other bundles provide features.  

2. Each bundle has its own config files that register menu items, services, routing, etc located in its respective Config folder.  The CoreBundle will auto load these via DI and/or events and thus there is not a need to write code to do so, unless you need a different structure/process.

3. Media assets for each bundle (except for images) go into the its respective Assets/css or Assets/js folder.  The assets helper will auto load these individually for the dev environment and/or compile them into one for prod.