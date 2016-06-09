You're using AuthMe? Why? LoginSecurity is where it's at ;)  
You can migrate from AuthMe to LoginSecurity 2.1 pretty easily  

### Requirements
In order to migrate from AuthMe to LoginSecurity, you need the following:  
* LoginSecurity 2.1 or higher  
* AuthMe hashing: SHA256  
* If you converted from xAuth to AuthMe at any point in time, it won't work  

### Conversion
Once you have checked whether or not you qualify, do the following.  
**SQLite (default):**  
1. Stop Server and delete `plugins/LoginSecurity/LoginSecurity.db`  
2. Enable whitelist and start server  
3. Copy the` authme.db` file in `plugins/xAuth` to `plugins/ LoginSecurity`  
4. Go to the console and type: `/lac dbimport authme sqlite`  
5. Wait for the process to complete  
6. Delete authme.db file from `plugins/LoginSecurity`  
**MySQL:**  
1. Stop Server and delete `plugins/LoginSecurity/LoginSecurity.db`  
2. Enable whitelist and start server  
3. Check your mysql settings from authme  
4. Go to the console and type: `/lac dbimport authme mysql <host> <user> <password> <database>`  
  4.1. Host needs the port at the end, ex. `localhost:3306`  
5. Wait for the process to complete  