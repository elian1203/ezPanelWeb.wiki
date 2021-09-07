## MySQL Set Up

Set-Up Steps:
1. Ensure you have MySQL installed on your Linux machine

        sudo apt install mariadb-server
2. Enter the MySQL console

        sudo mysql
3. Create database

        CREATE DATABASE ezpanel;
4. Create user (replace username and password with something else)

        CREATE USER 'username'@'localhost' IDENTFIED BY 'password';

5. Grant privileges to database (again replace username with what you specified above)

        GRANT ALL PRIVILEGES ON ezpanel.* TO 'username'@'localhost';
        FLUSH PRIVILEGES;
6. Exit MySQL Console (Ctrl+D)

Your MySQL server is now ready to go!