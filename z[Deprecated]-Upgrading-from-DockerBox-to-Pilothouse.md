***Note: This information is no longer relevant, and will soon be removed.***

Due to the name change from DockerBox to Pilothouse (#30, #44) a number of things have changed that will require action on your part to keep from losing data. Of most concern is the MySQL data, which will be lost due to the container name changing. Follow the following steps to backup your MySQL databases, upgrade to Pilothouse, and import the backed up data.

1. Make sure you are using Docker 1.13 or higher, and that you are on a commit prior to the one in which I renamed everything. Running `git checkout a0f282bfdb0ff3fe8d07771baf792a4a04697590` will put you where you want to be.

2. Start DockerBox if it's not already running  
   `dockerbox up`

3. Export all databases to one file, `mysql.sql`, stored in the DockerBox root directory. Change to the Dockerbox root directory and run the following command:  
   `dockerbox compose exec mysql /usr/bin/mysqldump -u root -proot --all-databases > mysql.sql`

4. Shut down DockerBox  
   `dockerbox down`

5. Pull the latest changes from GitHub  
   `git checkout master && git pull --ff`

6. If you have a `dockerbox.ini` file, rename it `pilothouse.ini`

7. Start up Pilothouse  
   `pilothouse up`

8. Copy the mysql backup file into the mysql container  
   `docker cp mysql.sql pilothouse_mysql_1:/mysql.sql`

9. SSH into the mysql container  
   `pilothouse compose exec mysql /bin/sh`

10. Inside the container, import the database backup  
    `mysql -u root --password=root < /mysql.sql`

11. Verify through Sequel Pro or something that the databases have been imported successfully.

12. Delete the mysql backup from the container (it will still exist on the host)  
    `rm /mysql.sql`

13. Exit the mysql container  
    `exit`

14. Clean up the old docker containers from your system  
    `docker system prune` [answer y]

15. Rename the `dockerbox` directory to `pilothouse` and [update your shell include path](https://github.com/Pilothouse-App/pilothouse/wiki/Shell-Include-Path-Configuration).

16. Update the Xdebug IDE key in your projects to `pilothouse`

17. Once you have verified that all the database data has been migrated and everything is well, delete (or save for a long-term backup) the mysql.sql file from the pilothouse directory.