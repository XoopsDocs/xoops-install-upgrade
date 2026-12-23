# After the upgrade

1. **Update the System module.** The wizard takes you there at the end. Without this step, the upgrade is not complete.

   ![Update the System module](../../.gitbook/assets/upgrade-06-update-system-module.png)

2. **Update the other modules of XOOPS:** Protector, User Profile and Private Messaging, if they are installed.

   ![Update the other modules](../../.gitbook/assets/upgrade-07-update-modules.png)

3. **Update your additional modules.** Look for newer versions, copy their files and select **Update**.
4. **Update the language pack**, if your site is not in English. See [Add a language](../../first-steps/firststeps/languages.md).
5. **Clear the caches** under **System → Maintenance**.
6. **Delete the upgrade folder.** The wizard has renamed it to `upgrade_remove_…`. If it could not do that, delete `upgrade`. Also delete every folder that starts with `install`.
7. **Check the site** while it is still turned off for visitors: home page, signing in, an article, a form, the search. Do the same in a browser window in which you are not signed in.
8. **Turn the site on** in the preferences.

Keep the backup until you are sure that everything works.

## Worth a look

* **Cookies:** under **General Settings** there are two settings for the session cookie. `Lax` is right for most sites. Turn on the one for HTTPS if your whole site uses HTTPS.
* **Two-factor sign-in:** it is off after the upgrade. See [Secure your site](../../first-steps/firststeps/secure.md).
* **Users have to sign in again** once, coming from 2.7.3 or earlier, even if they chose to be remembered.
