# Run the upgrade

Open the folder `upgrade` of your site in the browser and sign in as administrator:

```text
https://example.com/upgrade/
```

> Coming from 2.7.4.2, you may have to sign in twice.

![Start of the upgrade](../../.gitbook/assets/upgrade-01.png)

1. Finish the [preflight check](preflight.md), if the wizard asks for it.
2. Confirm that you have a backup.
3. Select **Continue**. The wizard compares your site with the new version and shows what is missing. Each **Continue** carries out one step.

   If it shows a list of files and folders instead, it needs [permission to write](ustep-03.md#the-wizard-cannot-write-a-file).

   ![A step was carried out](../../.gitbook/assets/upgrade-05-applied.png)

4. The wizard may offer to remove old files that XOOPS no longer uses. Read the list before you agree, in case your own theme uses one of them.
5. Select **Finish and rename the upgrade folder**.

The wizard checks what your site needs, not only its version number. So it can show a step even if you upgraded recently. Carry it out; it does no harm to run the wizard twice.

You can change the language of the wizard at the top of the page.

## What the steps do

| Step | The most important changes |
| :--- | :--- |
| 2.5.10 to 2.5.11 | Can also appear on a site with 2.5.11. Among other things, it removes old `index.html` files that were replaced by `index.php`. |
| 2.5.11 to 2.7.0 | New table `tokens`, for example for links to reset a password. Settings for safer cookies. Longer fields for passwords of banner clients and names of images. Old libraries are removed from Protector. |
| 2.7.0 to 2.7.1 | Checks the templates and clears the compiled ones |
| 2.7.1 to 2.7.3 | Faster comments, setting for "Who is online" |
| 2.7.3 to 2.7.4 | Two-factor sign-in, settings for the editors, more smileys |
| 2.7.4 to 2.7.5 | Protection of `xoops_data` on Apache 2.4, faster cleaning of old sign-ins, removal of files that are no longer used |

Your articles, users, images and settings stay as they are.

> **XOOPS 2.8:** One more step prepares the site for several languages. It adds two tables, for languages and for your own texts, and a field for the language of each user.

Next: [After the upgrade](ustep-04.md)
