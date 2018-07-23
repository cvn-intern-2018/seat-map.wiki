# Requirements
* [Composer](https://getcomposer.org/download/)
# Clone source
First, you need to clone source code from github:
```
git clone https://github.com/cvn-intern-2018/seat-map.git seat-map
```
Then install the project's vendor
```
cd seat-map
composer update
```
# Initialize database
1. Create database with name cybo
2. Import the latest sql file in the repo with the format `cybo__yyyy-mm-dd.sql`.
3. Create a database admin account with all the privileges working with the database and a user with select and update privilege only.

_**Note**: Write down your accounts and passwords because you will need it to configure the system_


# Config system
Create a `.env` file in the root of the project and copy those configs to it. 
```
APP_NAME=Laravel
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=YOUR_DATABASE_NAME
DB_USERNAME=YOUR_DATABASE_ADMIN_NAME
DB_PASSWORD=YOUR_DATABASE_ADMIN_PASSWORD
DB_USERNAME_USER=YOUR_DATABASE_USER_NAME
DB_PASSWORD_USER=YOUR_DATABASE_USER_PASSWORD

BROADCAST_DRIVER=log
CACHE_DRIVER=file
SESSION_DRIVER=file
SESSION_LIFETIME=120
QUEUE_DRIVER=sync

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_DRIVER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```
Update the values of `YOUR_DATABASE_NAME`, `YOUR_DATABASE_ADMIN_NAME`, `YOUR_DATABASE_ADMIN_PASSWORD`, `YOUR_DATABASE_USER_NAME`, `YOUR_DATABASE_USER_PASSWORD` as the values of your database you have configured.

Then, generate application key by open a command-line/terminal at your project root and enter:
```
php artisan key:generate
```

After everything's configured, try to start the project by:
```
php artisan serve
```
# Seeding data 
To set some test data for the project, first make sure there no data in your database (empty tables only). Then open terminal at the root of the project and type:
```
composer dump-autoload
php artisan db:seed 
```
Command `composer dump-autoload` is needed for the first time after you clone/pull source from git.

You can preview your seeding data at `database/seeds`.
Default Admin:
- Username: "Admin".
- Password: "123456".
You can also create your seeding data by command
```
php artisan make:seeder YourSeederName
```
Your seeder file will be create in the same folder. Insert some seeding data just like other seeder file in that folder then add your seeder to the `DatabaseSeeder.php` file.

Read more on [Laravel Seeding Document](https://laravel.com/docs/5.6/seeding)