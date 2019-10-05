## Welcome to the SRKAS wiki!


### File Whereabouts

- Modify database username and password, mail-driver and other email related connections, etc. are included in .env file. Modify it according to your needs.

- The artisan file is used for managing the local server.

- The main files including layouts for UI. Path-> resources/views/layouts

- The main file for the dashboard is present in resources/views/dashboard

- The main file for the employee management is present in resources/views/employees

- The file for footer and  side navigations are present in resources/views/inc




#### What is Laravel ?
Laravel is a popular PHP framework, used for the development of MVC web applications.Laravel is a popular PHP framework, used for the development of MVC web applications.Laravel is a popular PHP framework, used for the development of MVC web applications.



## BRIEF OF THE PROJECT AND ITS POTENTIAL USERS..

- It can be used by the colleges/universities for employee's database management.

- This Application is based on php Laravel, Materialize-css version 1.0.0 alpha-4 , material icons.



## PRE-REQUISITES.

### php, laravel, lamp, mysql.



## INSTALLATION STEPS..

- make sure you already have xampp or wamp installed if you are on windows machine, mamp for mac , and lamp for linux.

- clone this repository to your local machine or just download the zip.

- install [Composer](https://getcomposer.org/download) first, then run this command in your command-line (you should be inside your project directory).
```bash
  composer install
```

- rename .env.example to .env and add your database and mail driver credentials.

- generate application key.

```bash
    php artisan key:generate
```

- create database tables.

```bash
    php artisan migrate
```

- create a default admin and genders.

```bash
    php artisan db:seed
```

- clear config (only if you make changes to .env file and restart the server if you are using laravel dev server).

```bash
    php artisan config:clear
```

- Link the storage folder for images.

```bash
    php artisan storage:link
```

- Start the development server.

```bash
    php artisan serve
```
> In Laravel, all the requests are directed to index.php in public directory so, please use a Virtual Host instead of opening it from http://localhost/your-laravel-project/public (It doesn't work that way).


