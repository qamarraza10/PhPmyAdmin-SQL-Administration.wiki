# ✓ Accessing a MySQL database on a server, creating a new user, granting permissions, and linking the user to a database.

# Accessing MySQL Database on Server

This guide provides a comprehensive step-by-step process for accessing a MySQL database on a server, creating a new user, granting permissions, and linking that user to a specific database.

## Table of Contents
- [1. Accessing the Server](#1-accessing-the-server)
- [2. Connecting to MySQL](#2-connecting-to-mysql)
  - [First Time Access](#first-time-access)
  - [Subsequent Access](#subsequent-access)
  - [Accessing Using Login Path](#accessing-using-login-path)
- [3. Checking Existing Users](#3-checking-existing-users)
- [4. Creating a Database User](#4-creating-a-database-user)
- [5. Granting Permissions](#5-granting-permissions)

## 1. Accessing the Server
- Log in to the server as the root account.

## 2. Connecting to MySQL

### First Time Access
If you are accessing the MySQL server for the first time and want to set a path:
- Execute the following command to create a login path:
  - `mysql_config_editor set --login-path=nameofdatabaseserverinaws -h pathofdatabaseserverinaws -u dbadminusername -p`

### Subsequent Access
If you have previously connected to the server and set a login path:
- Use the following command to connect to MySQL:
  - `mysql -h pathofdatabaseserverinaws -u dbadminusername -p`

### Accessing Using Login Path
If you created a login path and wish to connect using it:
- Use the command:
  - `mysql --login-path=nameofdatabaseserver`

## 3. Checking Existing Users
Before creating a new user, you may want to check the existing users on the MySQL server:
- Run the following command:
  - `SELECT user, host FROM mysql.user;`

## 4. Creating a Database User
To create a new user, you can either use the command line or the phpMyAdmin GUI. If using the command line:
- Use the following command to create a new user:
  - `CREATE USER 'username'@'host' IDENTIFIED BY 'password';`
- Choose the appropriate value for `host`:
  - Use `'localhost'` to allow connections only from the local machine (i.e., the server where MySQL is running).
  - Use `'%'` to allow connections from any host.

## 5. Granting Permissions
After creating the user, you need to grant permissions for the database:
- Execute the command to grant permissions:
  - `GRANT ALL ON databasename.* TO 'db_username'@'%';`
- Replace `databasename` with the name of your specific database and `db_username` with the username you just created.
----------------------------------

* Rough document Info to Access server as a root account 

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