# What has changed

What the new versions mean for your site. Every change is listed in the [changelog](https://github.com/XOOPS/xoops/blob/2.7.x/docs/changelog.270.txt).

## XOOPS 2.7, coming from 2.5

| Change | What it means for you |
| :--- | :--- |
| PHP 8.2 or higher, MySQL 5.7 or higher | Check your hosting account before the upgrade |
| Smarty 4 in place of Smarty 3 | Older themes and modules may need changes. The [preflight check](upgrading/upgrade/preflight.md) finds them. |
| PHP libraries in `xoops_lib/vendor` | Many more files to upload. For an upgrade, [replace this folder](upgrading/upgrade/ustep-01.md#copy-the-new-files). |
| New themes `xbootstrap5`, `xswatch5`, `xtailwind`, `xtailwind2` | The older Bootstrap themes are no longer in the package. If your site uses one, it stays on your server. |
| Light and dark mode in the admin themes `default` and `transition`; new admin theme `modern` | Use the switch in the header |
| Two-factor sign-in \(since 2.7.4\) | You can [turn it on](first-steps/firststeps/secure.md) |
| Safer cookies and sign-in | Users sign in again once after the upgrade |

The order of the installation pages, the division into `mainfile.php` and `secure.php`, and the way modules are installed have stayed the same.

**DebugBar** is a separate module. It is meant for developers, and you can [download it](https://github.com/XoopsModules27x/debugbar/releases).

## XOOPS 2.8

2.8.0 is an alpha release for testing.

| Change | What it means for you |
| :--- | :--- |
| PHP 8.4 or higher | Check your hosting account |
| Smarty 5 in place of Smarty 4 | Module and theme templates that use removed functions need an update |
| Several languages on one site | Visitors choose their language. Group names, slogan and footer follow it. See the [tour with pictures](first-steps/firststeps/multilingual.md). |
| Language packs in the administration area | No more copying of files |
| A theme for a single module | The pages of a module can have [their own theme](first-steps/firststeps/multilingual.md#give-a-module-its-own-theme) |
| One page for the permissions of a module | Used by User Profile, and open to other modules |
| TinyMCE 5 is no longer included | Choose another editor before you delete its folder |
| XML-RPC will be removed before the final release | If you publish with an external program over XML-RPC, look for another way |

The complete list is in the [changelog of 2.8](https://github.com/XOOPS/xoops/blob/2.8.x/docs/changelog.280.txt).
