# Preflight check

Templates decide how themes and modules show their content. XOOPS 2.7 uses version 4 of the template engine Smarty, and some templates written for XOOPS 2.5 no longer work with it. The preflight check finds them before your visitors do.

The upgrade wizard takes you to this check. You can also open it directly:

```text
https://example.com/upgrade/preflight.php
```

Sign in with an administrator account.

## Run the check

| Field | What to enter |
| :--- | :--- |
| Template Directory | Leave it empty to check all themes and modules, or enter one folder, such as `/themes/mytheme/` |
| Template Extension | Leave it empty |
| Scan mode | **Both \(recommended\)** |
| Yes | Leave it off for the first run. With it, the check repairs what it can. |

Select **Run Scan**.

## Understand the result

![Result of the preflight check](../../.gitbook/assets/upgrade-02-preflight.png)

| Result | What to do |
| :--- | :--- |
| **Smarty 4 blockers** | These templates contain PHP code. They will not work. Update the module or theme, or change the template. |
| **Forward-compatible \(auto-fixable\)** | Tick **Yes** and run the scan again. The old template is kept as a file that ends with `.preflight-bak`. |
| **Manual rework** | These templates work in 2.7, but not in 2.8. Plan the change; it does not stop the upgrade. |

**Blockers in an older module:** if you update the module after the upgrade anyway, you can accept the list and go on. The update replaces those templates. This applies, for example, to Publisher 1.8.

**Blockers in your own theme:** choose a theme that comes with XOOPS, such as `xbootstrap5`, and repair your theme later.

Run the scan again after each change. Then select **End scan / proceed**.

> **XOOPS 2.8:** 2.8 uses Smarty 5. Run the check while you are still on 2.7.5, and correct the items under **Manual rework** as well.

Next: [Run the upgrade](ustep-02.md)
