# Build a multilingual site (XOOPS 2.8)

XOOPS 2.8 makes multilingual sites part of the core. This tutorial takes you from a fresh English site to one that greets every visitor in the right language, and then shows what two sample modules, PTT News and Umami, can do with it.

All pictures come from **XOOPS 2.8.0 Alpha 3**. This is a test release: please try it on a test site, not on a live one. The easiest way to follow along is the [Developer Preview pack](https://github.com/XoopsModulePack/280-Alpha3), which includes the sample modules. It also includes all 37 languages already, so [Install a language](#install-a-language) is only needed if you installed the plain XOOPS package.

## Install a language

XOOPS comes in English. All other languages are separate packs from [XoopsLanguages](https://github.com/XoopsLanguages), and you install them right from the administration area.

1. Open **System → Languages**.
2. Scroll to **Available Core languages on GitHub (not installed)**. XOOPS now asks GitHub about each pack. The checkboxes unlock when it has checked them all, which can take a moment.
3. Select the languages you want. The filter helps you find one by name or code.

![The list of available languages with Arabic, French and German selected](../../.gitbook/assets/multilingual-01-available-languages.png)

4. Below the list, select **I confirm this change** and click **Download / install selected**.

![The confirmation checkbox and the Download / install selected button](../../.gitbook/assets/multilingual-02-confirm-download.png)

The status "Available" means that the pack was made for your version of XOOPS. For a pack made for an older version, you also have to accept that some texts may be missing. Missing texts appear in English.

> **Tip:** The installer can download language packs too, so a new site can speak your language from its first page.

## Enable and disable languages

A new language is installed, but not yet active. Your visitors do not see it until you enable it. That gives you time to check it first.

![Five installed languages, not yet enabled](../../.gitbook/assets/multilingual-03-installed-not-enabled.png)

- **Enable one language:** click **Enable** in its row.
- **Enable several:** select them and click **Enable selected**.

![The same languages, now enabled](../../.gitbook/assets/multilingual-04-enabled.png)

Every enabled language offers these actions:

| Action | What it does |
|---|---|
| **Disable** | Takes the language off your site. The files stay, so you can enable it again at any time. |
| **Make default** | Makes it the language for visitors who have not chosen one. |
| **Delete** | Removes the language files. XOOPS keeps a backup. English and the default language are protected. |
| **Edit** | Changes details such as the name or the fallback language. |

**Flags.** XOOPS assigns a flag to each language. If you prefer another one, for example the Brazilian flag for Portuguese, choose it from the list and click **Save**.

**Is everything in order?** Open **Advanced locale settings and health**. Seven checks tell you whether all languages are registered and their files are in place.

![The health check with seven passed checks](../../.gitbook/assets/multilingual-10-health.png)

## What your visitors see

### The Language block

Visitors switch the language with the **Language Switcher** block. Here is the same site in English and in Arabic. Arabic is written from right to left, and XOOPS mirrors the whole page.

![The home page in English and in Arabic](../../.gitbook/assets/multilingual-08-home-english-arabic.png)

You choose how the block looks under **System → Blocks**: edit the **Language Switcher** block and change **Language display**.

![The options of the Language block](../../.gitbook/assets/multilingual-06-block-options.png)

The four displays are a grid of flags, flags with names, names only, and a dropdown:

![The four displays of the Language block](../../.gitbook/assets/multilingual-07-block-displays.png)

> **Tip:** In Alpha 3, set **Columns** to 2 for flags with names in a side column. With the default of 5, long names break in the middle. The next test release takes care of this by itself.

### The language of the browser

By default, new visitors see the default language of your site. You can let them start in the language of their browser instead. Select this option on the **Languages** page and click **Save**:

![The option to use the language of the browser](../../.gitbook/assets/multilingual-05-browser-language.png)

A visitor with a French browser then sees your site in French, provided French is enabled. A visitor whose language you do not offer sees the default language.

### The language of a member

Members choose their language in their profile, and notification mails arrive in that language too.

![The language field in the user profile](../../.gitbook/assets/multilingual-09-profile-language.png)

### Who decides?

XOOPS uses the first of these that names an enabled language:

1. the language the visitor has just chosen, with the block or `?lang=` in the address
2. the language in the profile of a signed-in member
3. the language the visitor chose on an earlier visit
4. the language of the browser, if you switched that on
5. the default language of the site

A link such as `https://example.com/?lang=de` opens your site in German. That is handy for newsletters and social media.

## Page language and content language

This is the most important idea in the whole tutorial. A page consists of two parts:

- **The page itself:** menus, buttons, messages. XOOPS and its language packs translate them.
- **The content:** your articles, recipes, products. XOOPS does not translate them. You write them in each language, and the module stores them.

Think of a museum. The language packs translate the signs on the walls. The guided tour is the content, and someone has to give it in each language.

That is why modules can offer two choices. In the address, `lang` stands for the language of the page and `locale` for the language of the content. The next two chapters show both at work.

## PTT News: one article, many languages

PTT News stores one article once and adds a translation for each language. PTT stands for *Parallel Translation Tables*.

Here you see both languages at work. On the left, the page is in English while the articles are in German. On the right, everything is in Arabic.

![PTT News with an English page and German articles, and the same page in Arabic](../../.gitbook/assets/multilingual-13-ptt-interface-content.png)

Look at the first article on the right: its title is in English. This article has no Arabic translation yet, so PTT News shows it in the fallback language. Your visitors never meet an empty page, and you can publish before every translation is ready.

### Write an article in several languages

Open **PTT News → Articles** and edit an article. Category, address and date exist once. Below them, each language has its own title, summary, text and search engine texts.

![Editing an article with sections for English and German](../../.gitbook/assets/multilingual-12-ptt-edit-article.png)

### See what is missing

**Content languages** lists the languages for articles and counts what is translated and what is missing. The column **Content fallback** shows which language appears when a translation is missing.

![The content languages of PTT News with translation counts](../../.gitbook/assets/multilingual-11-ptt-content-languages.png)

These languages do not depend on the installed language packs. You can write articles in Bulgarian even if your site has no Bulgarian menus.

### Read more in the module itself

The first sample article, **"PTT News: A Guide to Multilingual Content in XOOPS 2.8.0"**, explains the idea in detail: the database tables, the fallback rules and how to use them in your own module. It is loaded when you install PTT News and has been translated into more than 30 languages, which makes it a good example of itself.

Developers also find a migration guide in the `docs` folder of the module.

## Umami: a magazine in two languages

Umami is a complete food magazine with recipes and articles in English and Spanish. It shows what a finished multilingual site can look like.

### Set it up

Open **Umami → Site setup**, select what you want and click **Apply selected choices**. You can run the setup again later without harm.

![Umami Site setup with its choices](../../.gitbook/assets/multilingual-14-umami-setup.png)

### Two languages on one page

The links at the top right switch the language of the recipes. On the left, the page is in English and the recipe in Spanish. On the right, both are in Spanish: "Recipes" has become "Recetas".

![A Spanish recipe on an English page and on a Spanish page](../../.gitbook/assets/multilingual-16-umami-interface-content.png)

### Translate a recipe

Open **Umami → Content** and edit a recipe. Each language has its own tab, and the tab shows how far the translation is. The star marks the original language.

![The language tabs English, Español and Français in the editor](../../.gitbook/assets/multilingual-15-umami-translation-tabs.png)

What belongs to the recipe itself, such as the picture, the cooking time and the tags, exists only once. Title, address, summary, ingredients and steps are written for each language. You can save a translation as a draft and publish it when it is ready.

### Add a third language

1. Open **Umami → Preferences**.
2. Add the language to **Content languages**, for example `en,es,fr`.
3. Edit a recipe. There is a new tab, **Français**, with the note "Not started".

## Give a module its own theme

Did you notice that Umami looks different from the rest of the site? A module can now have a theme of its own. On the left is the home page with the theme of the site, on the right Umami with its own theme:

![The home page with the site theme and Umami with its own theme](../../.gitbook/assets/multilingual-18-site-theme-module-theme.png)

### For site owners

If a module offers the setting, you find it in its preferences. Choose a theme, or the site default to go back:

![The Module theme setting in the Umami preferences](../../.gitbook/assets/multilingual-17-module-theme-preference.png)

The choice stays until you change it. It applies to the public pages of this module only. The home page always keeps the theme of the site, even if you make the module your start page.

### For module developers

Your module needs one setting with the name `theme`. XOOPS does the rest. Add this to `xoops_version.php`:

```php
$modversion['config'][] = [
    'name'        => 'theme',
    'title'       => '_MI_MYMODULE_THEME',
    'description' => '_MI_MYMODULE_THEME_DESC',
    'formtype'    => 'theme',
    'valuetype'   => 'text',
    'default'     => '',
];
```

- `'default' => ''` keeps the theme of the site until the owner chooses another one. If your module comes with its own theme, enter the name of its folder instead, as Umami does.
- Define the two texts in `language/english/modinfo.php`.
- Update the module, so that XOOPS adds the new setting.

If the chosen theme is missing, XOOPS uses the theme of the site. Nothing breaks when somebody deletes a theme folder.

## More that is new in 2.8.0

- **Permissions at a glance.** The Profile module shows all its permissions on one page. You can filter the list, copy the rights of one group to another and swap rows and columns. The page comes from XMF, so other modules can use it too.

![The new permissions page of the Profile module](../../.gitbook/assets/multilingual-19-permissions.png)

- **Names that translate themselves.** Block titles, group names, the slogan and the footer appear in the language of the visitor. When you upgrade, texts you wrote yourself stay as they are.
- **An editor that speaks your language.** TinyMCE 7 follows the language of the site. It replaces TinyMCE 5.
- **One feed for your news.** The site feed contains the newest articles of Publisher and News. Articles for members stay with members.
- **A modern foundation.** XOOPS 2.8 uses Smarty 5 and needs PHP 8.4 or higher. Older modules and themes that use removed Smarty features need an update.
- **More for module developers.** XMF 1.6 adds translations, permissions, versions of content, and import and export. The [XMF Cookbook](https://xoops.gitbook.io/xmf-cookbook/) has recipes for each of them.

## If something does not work

| What you see | What to do |
|---|---|
| No language packs are listed | The server cannot reach GitHub, or the PHP extensions cURL or Zip are missing. The page tells you the reason. Then click **Refresh pack index**. |
| The checkboxes cannot be selected | XOOPS is still checking the packs. Wait until the counter below the list is complete. |
| A language is installed, but visitors do not see it | Enable it. Then check that the **Language Switcher** block is visible. |
| You changed a language file, and the old text is still there | Click **Purge translation cache** on the **Languages** page. |
| You replaced a text under **Plain-text translation overrides**, and nothing changes | This works only for modules that load their texts with the translation functions of XMF. In Alpha 3, the texts of the core and of the sample modules do not use them yet. |
| XOOPS refuses to update a language | Its files were copied by hand or changed. Delete the language on the **Languages** page and install it again. |

## Your turn

You now know everything you need for a site in several languages. Try it, and tell us what you find:

- Problems with XOOPS: [GitHub](https://github.com/XOOPS/xoops/issues)
- A translation that could be better: [XoopsLanguages](https://github.com/XoopsLanguages)

The photos of the Umami demonstration are by Keith Jay, Elliot Ward and Cristina Chumillas, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
