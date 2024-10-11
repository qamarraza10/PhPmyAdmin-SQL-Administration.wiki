# Accessing MySQL database on server and creating a new user and granting permissions and linking user to database

* Access server as a root account 

--/ Connect to the MYSQL server by the command if you are accessing it for first time and also want to add a path:
* mysql_config_editor set --login-path=nameofdatabaseserverinaws -h pathofdatabaseserverinaws -u dbadminusername -p

--/ Connect to the MYSQL server by command and enter password if you already access it before and already added path: 
* mysql -h pathofdatabaseserverinaws -u dbadminusername -p

--/ enter the login path of the database you want to connect that you set for first time when you created a login path
* mysql --login-path=nameofdatabaseserver

--/ Create database by login into the PhPmyAdmin GUi Local host database on the browser

--/ To check list of already existing users
* SELECT user, host FROM mysql.user;

--/ Then create a user and after the @ choose according to the scenario: 'localhost': The user can only connect from the local machine (i.e., the server where MySQL is running) '%': The user can connect from any host. 


* CREATE USER 'username'@'host' IDENTIFIED BY 'password';

*  GRANT ALL ON databasename.* to 'db_username'@'%;


# Optional::
## Connecting to MySQL Database: Secure & Direct Methods

This guide explains two methods for connecting to a MySQL database: using `mysql_config_editor` to store credentials securely for repeated use, and directly connecting by passing credentials via the command line.

## Method 1: Storing Credentials Securely with `mysql_config_editor`

This method sets up a **login path** that securely stores connection credentials in an encrypted file, allowing for quick, secure connections in the future without needing to re-enter credentials.

### Command:
mysql_config_editor set --login-path=finalent-1 -h finalent-1.cluster-ck4as4ugzudr.ap-east-1.rds.amazonaws.com -u fpadmin -p

### Explanation:
- **Purpose**: Set up a login path (`finalent-1`) with connection details (host, user, and password) stored in an encrypted file (`~/.mylogin.cnf`).
- **Usage**: After running this command, you can connect to the MySQL database without needing to re-enter credentials, simply by using:
  mysql --login-path=finalent-1

- **Advantages**:
  - Credentials are securely encrypted.
  - Simplifies future connections (no need to specify host, user, or password every time).

### Example Workflow:
1. Run the command to set the login path.
2. For future connections, use:
   mysql --login-path=finalent-1
   
This command will automatically use the stored credentials for quick, secure access.

---

## Method 2: Direct Connection Using Command Line

This method connects to the MySQL database directly by specifying the hostname, username, and password each time you run the command.

### Command:
mysql -h finalent-1.cluster-ck4as4ugzudr.ap-east-1.rds.amazonaws.com -u feadmin -p

### Explanation:
- **Purpose**: Immediately connect to the MySQL server using the specified host (`-h`), username (`-u`), and prompting for the password (`-p`).
- **Usage**: You will be prompted for the password upon execution. This method is typically used for **one-time connections** or when you don’t want to store credentials.

- **Advantages**:
  - Suitable for quick, ad-hoc connections.
  - Password is prompted securely rather than passed in plaintext.

### Example Workflow:
1. Run the command:
   mysql -h finalent-1.cluster-ck4as4ugzudr.ap-east-1.rds.amazonaws.com -u feadmin -p
2. Enter the password when prompted.
--- 