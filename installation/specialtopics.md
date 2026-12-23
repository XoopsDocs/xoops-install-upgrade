# SELinux

Some Linux servers use SELinux, for example Red Hat Enterprise Linux, AlmaLinux, Rocky Linux and Fedora. There, a program needs more than the usual permissions to write to a folder. If the installer reports that it cannot write although the permissions are right, this is often the reason.

You need administrator rights on the server. Adapt the paths.

Allow writing to the folders that XOOPS uses. These settings stay when the system is relabeled:

```text
semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/uploads(/.*)?"
semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/xoops_data(/.*)?"
restorecon -Rv /var/www/html/uploads /var/www/xoops_data
```

For the installation, also allow writing to `mainfile.php`. Copy an empty one from the folder `extras` of the package first:

```text
chcon -t httpd_sys_rw_content_t /var/www/html/mainfile.php
```

After the installation, undo this:

```text
restorecon -v /var/www/html/mainfile.php
```

Allow what XOOPS needs beyond that:

| Command | For |
| :--- | :--- |
| `setsebool -P httpd_can_sendmail 1` | Sending e-mail with the mail program of the server |
| `setsebool -P httpd_can_network_connect 1` | Connections to other servers: mail servers, feeds, language packs |
| `setsebool -P httpd_can_network_connect_db 1` | A database on another server |

If `semanage` is missing, install the package `policycoreutils-python-utils`.
