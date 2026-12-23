# Secure your site

Sign in with your administrator account and open the administration area. XOOPS shows a warning there for some of these points until they are done.

1. **Delete the installer.** No folder with a name that starts with `install` may remain in the web root.
2. **Protect mainfile.php.** It should be read-only. In your FTP program, set the permissions of `mainfile.php` and of `data/secure.php` in your `xoops_data` folder to `444`.
3. **Move `xoops_data` and `xoops_lib`** out of the web root, if they are still in it. [How to do that](move-folders.md)
4. **Install Protector** if you did not select it in the wizard. Open it under **Modules** and read its security advice.
5. **Use HTTPS.** Most hosts offer free certificates. If you switch later, change `XOOPS_URL` in `mainfile.php` to the new address.
6. **Turn on two-factor sign-in**, at least for administrators. In the preferences, set **Two-factor authentication** to **Optional**. Each user can then switch it on in the own account settings. PHP needs the `sodium` extension for this.
7. **Keep XOOPS and your modules up to date.** On [GitHub](https://github.com/XOOPS/xoops), choose **Watch → Custom → Releases** to get a message for each release.

> The warnings in the administration area can be switched off with `'admin_warnings_enable' => 0` in `xoops_data/configs/xoopsconfig.php`. Do this only when you know why one of them does not apply to your site.
