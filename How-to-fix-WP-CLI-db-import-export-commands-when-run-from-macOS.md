When using Pilothouse, the WP-CLI `db import`/`export` commands do not work out-of-the-box when WP-CLI is run *from the host*, since they use the `mysql` and `mysqldump` CLI commands internally, and those utilities are not available on macOS unless you install the full MySQL server package using something like Homebrew.

However, we wouldn't want to install the full MySQL server package on macOS, since a MySQL server is already running in Docker and we only need the `mysql` and `mysqldump` CLI utilities on the host.

While you can always run WP-CLI `db` commands inside the Docker containers where the MySQL client is installed, using `pilothouse wp db import`/`export`, that's not as convenient as running WP-CLI directly from the host.

With a little bit of work, we can install the `mysql` and `mysqldump` standalone CLI utilities on macOS, by extracting them from the [MySQL Workbench](https://www.mysql.com/products/workbench/) download package. MySQL Workbench is a free/open source app from Oracle, which includes the `mysql` and `mysqldump` commands inside the app. However, you don't need to install the MySQL Workbench app on your system, just follow these simple steps to copy the CLI utilities from the download package to your system:

1. Go to [https://dev.mysql.com/downloads/workbench/](https://dev.mysql.com/downloads/workbench/) and download the  MySQL Workbench app.
2. Double click on the MySQL Workbench DMG file to mount the disk image.
3. Run the following command to copy the `mysql` and `mysqldump` CLI utilities from the disk image to your system (You may need to adjust the version number from the example shown here if you downloaded a newer version):
   ```
   cp /Volumes/MySQL\ Workbench\ community-6.3.10/MySQLWorkbench.app/Contents/MacOS/mysql* /usr/local/bin
   ```
4. Unmount the disk image and delete the downloaded DMG file, if desired.

Now, the WP-CLI `db import`/`export` commands should work as expected when WP-CLI is run from the host.

You can also run the `mysql` and `mysqldump` CLI utilities directly from your macOS command line. Connect to the host `mysql`, with the username `pilothouse` and password `pilothouse`:
```
mysql -h mysql -u pilothouse -p"pilothouse"
```