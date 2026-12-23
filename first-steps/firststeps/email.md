# Set up e-mail

XOOPS sends e-mail when someone registers, forgets a password or gets a notification. Test this before you open the site.

![E-mail settings](../../.gitbook/assets/xoops-04-email-setup.png)

## How to send

| Method | When to use it |
| :--- | :--- |
| PHP mail\(\) | The simplest way. It works on many hosting accounts, but messages end up in the spam folder more often. |
| sendmail | On your own server with a working mail program |
| SMTP | A mail server that needs no password, usually on the same machine |
| SMTPAuth | A mail server with user name and password. **The best choice for most sites.** |

## The mail server

For SMTPAuth, enter the server, the user name and the password of a mailbox. Your host tells you the server name. You can add the kind of encryption and the port:

* `tls://smtp.example.com:587`
* `ssl://smtp.example.com:465`

Use an address of your own domain as the sender. Many mail services, among them Gmail, require an app password in place of your normal one.

## Test it

Use **Lost your Password?** on your site with your own account, or register a test user. If nothing arrives:

* Look in the spam folder.
* Check server, port and encryption with the documentation of your host.
* Some hosts block connections to other mail servers. Ask them.

XOOPS uses the library PHPMailer. Its [troubleshooting page](https://github.com/PHPMailer/PHPMailer/wiki/Troubleshooting) explains most error messages.
