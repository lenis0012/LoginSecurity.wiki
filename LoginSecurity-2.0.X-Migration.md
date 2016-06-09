If you are currently using LoginSecurity v2.0.X, you're gonna want to read this page for instructions on upgrading.

Once you start your server with LoginSecurity 2.1+, it will scan your LoginSecurity folder for a file named "users.db"  
If this file exists, LoginSecurity will proceed to convert your SQLite database.
Before you upgrade, please read the following changelog.

**Changelog:**  
* Added hashing with SCrypt, Argon2, PBKDF2, SHA3 and WHIRLPOOL
* Added serveral new configuration options, allowing for more in-depth configurations of your server
* Added an "Action-based methodology", giving users and administrators a better overview.
* Dropped support for poor hashing algorithms like MD5, SHA1, PHPBB3 (only for new users, converts fine)

**Step 1: Loading driver  **  
During this step, LoginSecurity loads the JDBC SQLite driver to modify the old database.  
If this step goes wrong, make a post under the issues section.

**Step 2: Loading upgrade query**  
During this step, LoginSecurity accesses it's internal data to find the queries for updating your database.  
If this step fails, make a post under the issues section.

**Step 3: Creating backup**  
During this step, LoginSecurity will make a backup of the old database, in case you are not happy and want to switch back to 2.0.X  
If this step fails, check file permissions in your server directory.

**Step 4: Executing query**  
During this step, LoginSecurity will execute the query, modifying your old database to use the format of the new version.  
If this step goes wrong, report to developer asap.

**Step 5: Finalizing**  
During this step, LoginSecurity will rename the modified database to the new file name.  
During this step, 2 types of errors can occur.  
If an error does occur, shut your server down and perform the following:  
Failed to delete old database: delete LoginSecurity.sql and rename users.db to LoginSecurity.db
Failed to rename new database: rename users.db to LoginSecurity.db

Please note that as of right now, MySQL conversion is not supported.  
This will be supported in the near feature, so stay on 2.0.X for now if you are using MySQL.