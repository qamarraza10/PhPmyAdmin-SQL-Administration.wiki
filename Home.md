Sure! Here’s a version of the document formatted for a GitHub Wiki, without using code blocks for the commands.

---

# Connecting to MySQL Database: Secure & Direct Methods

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

## Key Differences Between Methods:

| Feature                    | Method 1: `mysql_config_editor`                | Method 2: Direct Connection        |
|----------------------------|-----------------------------------------------|-----------------------------------|
| **Credential Storage**      | Securely stored and encrypted in `~/.mylogin.cnf` | Prompted on every connection     |
| **Ease of Use**             | Simplifies repeated connections               | Requires credentials each time    |
| **Security**                | Credentials encrypted and not exposed         | Credentials visible on the command line (except password) |
| **Use Case**                | Frequent or regular database connections      | One-time or ad-hoc connections    |

---

Both methods provide ways to connect to a MySQL database, but the choice depends on your use case. For frequent, secure connections, `mysql_config_editor` is ideal. For quick, one-time connections, using the direct command line approach works best.

--- 