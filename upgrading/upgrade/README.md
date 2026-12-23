# Upgrade: overview

An upgrade has two parts: you copy the new files over the old ones, and the upgrade wizard adapts the database.

**Try it on a copy of your site first.** [Move a site](../../moving-a-site/moving.md) describes how to make one.

## Which way for which version?

| Your version | What to do |
| :--- | :--- |
| 2.7.0 to 2.7.4, or a test version of 2.7.5 | Upgrade directly |
| 2.5.11 | Upgrade directly. Check your PHP version first: 2.7 needs PHP 8.2 or higher. |
| Older than 2.5.11 | Upgrade to [2.5.11](https://github.com/XOOPS/xoops/releases/tag/v2.5.11.5) first and check the site. Then change the PHP version and upgrade to 2.7. |

You find your version in the administration area.

> **XOOPS 2.8:** We recommend to upgrade to 2.7.5 first, check the site, and then go on to 2.8. It needs PHP 8.4 or higher.

## The steps

1. [Back up](ustep-01.md) the files and the database, and turn the site off.
2. [Copy the new files](ustep-01.md#copy-the-new-files). Replace the folder `vendor` in `xoops_lib`; do not copy over it.
3. Run the [preflight check](preflight.md). It looks for templates that no longer work.
4. [Run the upgrade](ustep-02.md).
5. [Update the modules, delete the upgrade folder](ustep-04.md), and turn the site on again.

For a small site, plan an hour. Most of the time goes into the backup and the upload.

If something goes wrong, see [Problems](ustep-03.md). What is new in 2.7 and what it means for your site is described in [What has changed](../../whats-new.md).
