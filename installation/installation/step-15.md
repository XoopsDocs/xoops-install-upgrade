# Finish

The last page confirms that your site is ready.

![The installation is complete](../../.gitbook/assets/installer-14.png)

While you see this page, the wizard cleans up:

* It renames the folder `install` to `install_remove_` and a random number, so that nobody can start it again.
* It makes `mainfile.php` and `secure.php` read-only, if the server allows it.

**Now delete the folder `install_remove_…`** from the web root. If it is still called `install`, delete that one.

![Delete the folder](../../.gitbook/assets/filezilla-04-cleanup.png)

If you see a file whose name starts with `install_cleanup_`, delete it as well. Normally it removes itself.

Next: [Secure your site](../../first-steps/firststeps/secure.md)
