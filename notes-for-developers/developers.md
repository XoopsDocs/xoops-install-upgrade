# Notes for developers

To work on XOOPS itself, use the source code from Git in place of a release package.

## The repository

All versions are in one repository, [XOOPS/xoops](https://github.com/XOOPS/xoops), with one branch for each line:

| Branch | Version |
| :--- | :--- |
| `2.5.x` | 2.5, security fixes only |
| `2.7.x` | 2.7, the current release |
| `2.8.x` | 2.8, in development |

Send pull requests to the branch they are for. Corrections for `2.7.x` are merged into `2.8.x` regularly, so you do not need a second pull request.

[Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) the repository, then clone your fork:

```text
git clone -b 2.7.x https://github.com/YOUR-NAME/xoops.git
```

## The libraries

**XOOPS 2.7:** the libraries are in Git, in `htdocs/xoops_lib/vendor`. There is nothing to install.

**XOOPS 2.8:** Git does not contain the libraries. Install them with [Composer](https://getcomposer.org/) from the root folder of the source code:

```text
cp composer.dist.json composer.json
cp composer.dist.lock composer.lock
composer install
```

`composer install --no-dev` leaves out the tools for tests. Use `install`, not `update`, to get the versions that XOOPS was tested with. Your own `composer.json` is ignored by Git and stays yours. Do not take one over from 2.7; it asks for Smarty 4.

## A local site

Point a virtual host of your web server to the folder `htdocs` of your clone. Then the site always runs with the files from Git. In WampServer, use **Add a Virtual Host** on its start page.

![Add a virtual host](../.gitbook/assets/wamp-vhost-03.png)

For Apache, it looks like this:

```text
<VirtualHost *:80>
    ServerName xoops.localhost
    DocumentRoot "c:/projects/xoops/htdocs"
    <Directory "c:/projects/xoops/htdocs/">
        Options +FollowSymLinks
        AllowOverride All
        Require local
    </Directory>
</VirtualHost>
```

Then open `http://xoops.localhost/` and install as described in this guide. On a computer that others cannot reach, `xoops_data` and `xoops_lib` can stay where they are.

At the end, the installer renames `install`. Git shows this as deleted files; do not commit that.

## Tools

* **Debugging:** copy `xoops_data/data/debug.dist.php` to `debug.php`. The comments in the file explain the settings.
* **[DebugBar](https://github.com/XoopsModules27x/debugbar):** a module that shows queries, templates and messages at the bottom of each page. Do not install it on a live site.
* **[XMF](https://github.com/XOOPS/xmf)**, the XOOPS Module Framework, is included. The [XMF Cookbook](https://xoops.gitbook.io/xmf-cookbook/) explains it with examples.

How to contribute is described in [CONTRIBUTING](https://github.com/XOOPS/xoops/blob/2.7.x/CONTRIBUTING.md).
