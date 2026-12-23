# Database

## Database connection

Enter the data of the database account that you got from your host.

![Database connection](../../.gitbook/assets/installer-05.png)

| Field | What to enter |
| :--- | :--- |
| Database | `mysql`, also for MariaDB. There is no other choice. |
| Server hostname | Often `localhost`. Some hosts use another name; look in your hosting account. |
| User name, Password | The database user |
| Use persistent connection | Leave it off, unless your host recommends it |

## Database configuration

![Database configuration](../../.gitbook/assets/installer-06.png)

| Field | What to enter |
| :--- | :--- |
| Database name | The database for XOOPS. If it does not exist, the wizard tries to create it. On many hosting accounts you have to create it yourself first. |
| Table prefix | The beginning of all table names. The wizard suggests one. Keep it, unless another XOOPS site uses the same database with the same prefix. |
| Database character set | Keep `utf8mb4`. It covers all languages and emoji. |
| Database collation | Keep the suggestion or leave it empty. It decides how texts are sorted. |

## If the connection fails

Check the user name and the password. On many hosting accounts, the names of the database and of the user start with the name of your account, such as `myaccount_xoops`. The user must also be assigned to the database.
