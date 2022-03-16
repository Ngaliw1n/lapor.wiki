
***
# **How to Install via composer or visual studio code**

1. On the root folder of your Laravel project, run clone this project via composer/terminal:
 
    `https://github.com/Ngaliw1n/lapor`

2. open `e-laporFixAdmin` folder and open your terminal inside that folder then run this code below (on composer or terminal vscode) :

   `composer install`

3. copy the `.env.example` file, and create new file `.env`

4. edit `.env` , on this parts :

   `DB_CONNECTION=mysql `

   `DB_HOST=127.0.0.1`

   `DB_PORT=3306`

   `DB_DATABASE=laravel   -> change to your database name`

   `DB_USERNAME=root      -> change to your database Username (by default xampp is root)`

   `DB_PASSWORD=          -> change to your databse password (for xampp default is null )`

5. open your terminal and run this code below to generate the app key:
   `php artisan key:generate`

6. open your terminal and type below code to migrate table for this app: 
   `php artisan migrate`

6. open your terminal and type this below code to create the default email adn password of admin and user :
   `php artisan db:seed CreateUsersSeeder`
   
   default user and password: 

    > admin
        email   : admin@elapor.com, 
        password: 123456 

    > user
        email   : user@elapor.com, 
        password: 123456

7. open your terminal and run this code below to start app:

   `php artisan serve`

   once you type that code, your app is ready on `http:127.0.0.1:8000` also dont forget to start tour server (example: xampp)

***

