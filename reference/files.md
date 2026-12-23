# Files the installer writes

The XOOPS package contains templates of the configuration files. Their names end with `.dist.php`. The wizard makes your own files from them.

**Written by every installation, also over existing files:**

| File | Contents |
| :--- | :--- |
| `mainfile.php` | Paths, address of the site, cookie domain |
| `xoops_data/data/secure.php` | Database: server, user, password, name, prefix, character set |

**Written only if they do not exist yet:**

| Folder | Files |
| :--- | :--- |
| `xoops_data/configs/` | `xoopsconfig.php` |
| `xoops_data/configs/captcha/` | Settings of the captcha |
| `xoops_data/configs/textsanitizer/` | Settings for texts: censoring, images, media and others |

The package itself does not contain `mainfile.php`, `secure.php` or `xoopsconfig.php`, only the templates. That is why your settings remain when you copy a new version over your site.

## Constants in mainfile.php

| Constant | Meaning |
| :--- | :--- |
| `XOOPS_ROOT_PATH` | The web root |
| `XOOPS_PATH` | The `xoops_lib` folder |
| `XOOPS_VAR_PATH` | The `xoops_data` folder |
| `XOOPS_TRUST_PATH` | The same as `XOOPS_PATH`, for older modules |
| `XOOPS_URL` | The address of the site |
| `XOOPS_COOKIE_DOMAIN` | The [cookie domain](../installation/installation/step-04.md#web-locations) |
| `XOOPS_COOKIE_DOMAIN_USE_PSL` | `true`: XOOPS recognizes domains such as `example.co.uk` correctly |

## Debugging

A site installed with 2.7.5 switches on debugging for developers with a file of its own: copy `xoops_data/data/debug.dist.php` to `debug.php` and follow the comments in it. Without this file, the site runs with the settings for live sites. Delete it when you are done.
