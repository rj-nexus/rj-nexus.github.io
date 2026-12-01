# Language Translate (Installer & System JSON)

This guide explains how to translate RJ Nexus into a new language, or how to improve an existing translation.

A complete language has **two parts**, and you should translate them in this order:

1. **The installer file** (`installer/lang/xx.php`): the text people see while installing RJ Nexus. This is the first thing a new user sees, so it comes first.
2. **The system JSON file** (`lang/xx.json`): the text of the admin panel and the website.

`xx` is your language code. Use the same code for both files (see [Choose your language code](#choose-your-language-code)).

> **Why this order?** Without the installer file, a visitor cannot even install the system in your language. Without the JSON file, the installed system stays in English. Both are needed for a complete translation.

If you only want to change the language of an existing website or translate a few strings from the admin panel, see [Language Settings, Add Language & Translation](#translations) instead. This page is for contributors who add or fix translation files in the repository.

---

## Quick links

**Installer**

- Folder with all installer languages: [`installer/lang/`](https://github.com/rj-nexus/rj-nexus/tree/main/installer/lang)
- Example of a finished installer file: [`installer/lang/nl_BE.php`](https://github.com/rj-nexus/rj-nexus/blob/main/installer/lang/nl_BE.php)
- Another example: [`installer/lang/de_CH.php`](https://github.com/rj-nexus/rj-nexus/blob/main/installer/lang/de_CH.php)

**System (admin panel and website)**

- Folder with all system languages: [`lang/`](https://github.com/rj-nexus/rj-nexus/tree/main/lang)
- The source language, always translate from this file: [`lang/en.json`](https://github.com/rj-nexus/rj-nexus/blob/main/lang/en.json)
- Examples: [`lang/de_CH.json`](https://github.com/rj-nexus/rj-nexus/blob/main/lang/de_CH.json) and [`lang/nl_BE.json`](https://github.com/rj-nexus/rj-nexus/blob/main/lang/nl_BE.json)

**Flags**

- Flag images live in [`public/images/flags/`](https://github.com/rj-nexus/rj-nexus/tree/main/public/images/flags)

**Related guides**

- [Supported Languages](#supported-languages)
- [Language Settings, Add Language & Translation](#translations)
- [Helper Functions (Developer)](#helper-functions) for the locale helpers
- [Developer Guide](#developer-guide) for setting up the project locally

---

## Choose your language code

Use a standard language code:

- A plain two-letter code for a whole language: `fr`, `ja`, `pl`.
- A language and region code when the region matters: `pt_BR` (Brazilian Portuguese), `zh_TW` (Traditional Chinese), `de_CH` (Swiss German), `nl_BE` (Belgian Dutch).

The code is **case sensitive** and must be written the same way in every file name. For example, `nl_BE.php` and `nl_BE.json`, never `nl_be.json`.

---

## Part 1: Translate the installer

### Step 1: Prepare

1. Fork the repository on GitHub and clone your fork.
2. Create a branch for your language, for example `translate-nl_BE`.
3. Copy a complete installer file from [`installer/lang/`](https://github.com/rj-nexus/rj-nexus/tree/main/installer/lang) (the English one is the best source) and name the copy after your language: `installer/lang/xx.php`.

### Step 2: Understand the file

The installer file is a PHP file that returns a list of `'key' => 'text'` pairs. This is how the beginning of the Dutch file looks:

```php
<?php
if (!defined('RJ_INSTALLER')) { http_response_code(403); exit; }

return [
    'title' => 'RJ Nexus-installatie',
    'sub' => 'Installatiewizard',
    'next' => 'Volgende',
    'back' => 'Vorige',
    'retry' => 'Opnieuw proberen',
    'install' => 'Nu installeren',
    // ...
];
```

There are three parts:

- **`<?php`** at the top. Never remove it.
- **The protection line** (`if (!defined('RJ_INSTALLER')) ...`). It blocks direct access to the file from a browser. Never change or remove it.
- **The list** after `return [`. This is the only part you translate.

**The left side (the key) is never translated. Only the text on the right side is.**

```php
'next' => 'Volgende',
 ^^^^       ^^^^^^^^^
 key        translate this
 (keep)     (your language)
```

### Step 3: Know what the keys mean

The installer has roughly 85 short texts. The key names tell you where each text is shown:

- **Buttons and navigation:** `next`, `back`, `retry`, `install`, `skip`, `check`, `delete_installer`
- **Step names** in the progress bar: `step1` to `step6` (Language, Requirements, Database, Administrator, Install, Finish)
- **Status labels:** `ok`, `fail`
- **Requirement checks:** `req_php`, `req_pdo`, `req_storage` and so on. These are the server checks, such as PHP version and folder permissions.
- **Database form:** `db_host`, `db_port`, `db_name`, `db_user`, `db_pass`, `db_test`, `db_ok`, `db_fail`
- **Site and administrator form:** `site_name`, `site_url`, `adm_name`, `adm_email`, `adm_pass`, `adm_pass2`, `adm_mismatch`
- **Installation progress:** `ins_work`, `ins_done`, `ins_sql_prompt`, `ins_sql_file`
- **Finish screen:** `fin_title`, `fin_sub`, `fin_security`, `fin_admin`, `fin_frontend`, `fin_delete_btn`
- **Ecosystem message:** `eco_desc`, `eco_migrate`, `eco_upgrade`
- **Welcome slides:** `intro_s1_title` and `intro_s1_desc` up to `intro_s5_title` and `intro_s5_desc`
- **Error messages:** `err_req`, `err_db`, `err_admin`, `err_inst`, `err_direct`

### Step 4: Translate carefully

**Apostrophes must be escaped.** Texts are written between single quotes, so an apostrophe inside a text would end it too early and break the whole file. Put a backslash before it:

```php
// Correct
'intro_s3_desc' => 'Bouw prachtige pagina\'s met RJBuilder.',

// Wrong: breaks the file with a syntax error
'intro_s3_desc' => 'Bouw prachtige pagina's met RJBuilder.',
```

This matters a lot for languages that use apostrophes often, such as French, Italian, Catalan and Maltese. Alternatively, wrap the text in double quotes, but then a `$` sign inside the text must be escaped as `\$`.

**Keep technical names unchanged.** Translate the description around them, but keep the technical part exactly as it is:

```php
'req_php' => 'PHP 8.2+',                      // keep
'req_pdo' => 'PDO MySQL',                     // keep
'req_storage' => 'storage/ schrijfbaar',      // keep "storage/", translate only "writable"
'req_env' => '.env schrijfbaar',              // keep ".env", translate only "writable"
```

**Keep names and abbreviations:** RJ Nexus, RJ CMS, RJBuilder, OpenRouter, Auto SEO, SEO, 2FA, WebP, SQL, URL, cURL, ZIP, JSON, PDO, MySQL.

**Keep the style of status labels.** In the original, `fail` is written in capital letters (for example `'MISLUKT'`). Keep that style, because the label appears as a short highlighted badge.

**Keep the `&` and other symbols** where they are, for example in `'Installatieprogramma verwijderen & Admin openen'`.

**Use one tone.** Choose the formal or informal form of "you" for your language and use it in every text. Formal is recommended for an installer.

**Do not leave English behind.** If a text is meant to stay the same in your language (for example `OK`), that is fine. Anything else should be translated.

### Step 5: Check the file

Run these commands from the repository root.

Check the PHP syntax:

```bash
php -l installer/lang/xx.php
```

Compare it with the English file to find missing, extra and untranslated keys. The `define` is needed because of the protection line at the top of every installer file:

```bash
php -r '
define("RJ_INSTALLER", true);
$en = require "installer/lang/en.php";
$xx = require "installer/lang/xx.php";
echo "Missing keys: ", implode(", ", array_diff(array_keys($en), array_keys($xx))), PHP_EOL;
echo "Extra keys: ", implode(", ", array_diff(array_keys($xx), array_keys($en))), PHP_EOL;
echo "Still identical to English: ", implode(", ", array_keys(array_intersect_assoc($xx, $en))), PHP_EOL;
'
```

Replace `en.php` with another complete installer file if the English one has a different name. Some entries under "Still identical to English" are expected, for example `req_php` or `ok`.

### Step 6: See it in the installer

Open the installer in a browser, choose your language on the first step and click through every step. Look for:

- Texts that are too long for a button.
- Broken characters (the file must be saved as **UTF-8**).
- Texts that do not make sense in context.

If your language does not appear in the installer's language list after you add the file, say so in your pull request so a maintainer can register it.

---

## Part 2: Translate the system JSON

After the installer, translate the file used by the admin panel and the website.

### Step 1: Prepare

1. Copy [`lang/en.json`](https://github.com/rj-nexus/rj-nexus/blob/main/lang/en.json) and name the copy after your language: `lang/xx.json`.
2. Translate the **values** only.

### Step 2: Understand the file

`en.json` is a list of `"English text": "English text"` pairs. The left side is the original English text, and the right side is what gets displayed. When you translate, you replace the right side:

```json
{
    "Save": "Opslaan",
    "Cancel": "Annuleren",
    "Gateway Timeout": "Gateway-time-out"
}
```

In the code, the system asks for a text with the English wording, for example `__('Gateway Timeout')`. It finds that exact wording on the left and shows the right side.

This leads to the most important rule:

> **Never change the left side.** The left side must match the English wording **exactly**, including capital letters, punctuation, dots, spaces and special characters. If you change even one character, the system will not find the key, and your translation will not be shown.

A missing key is not an error. The system simply shows the English text for it. This is why a partial translation still works, and why it is safe to translate in several pull requests.

### Step 3: Translate carefully

**Placeholders must stay exactly the same.** Words that start with a colon, such as `:name`, `:count` or `:attribute`, are replaced by real values at runtime. Never translate them, never remove them, and never add spaces inside them. You can move them to a different place in the sentence if your grammar needs it:

```json
{
    "Welcome back, :name": "Bienvenue, :name",
    "You have :count new messages": "Vous avez :count nouveaux messages"
}
```

**Keep HTML and symbols unchanged.** Translate only the visible words:

```json
{
    "Read the <a href=\"/docs\">documentation</a>": "Lees de <a href=\"/docs\">documentatie</a>"
}
```

Keep tags such as `<b>`, `<a href="...">`, `<br>`, entities such as `&amp;`, and URLs.

**Escape double quotes.** A double quote inside a text must be written as `\"`, as in the example above. A plain `"` breaks the file.

**Keep plural forms.** If a text contains a `|` (pipe) separating singular and plural forms, keep the same structure and translate each part. Languages with more than two plural forms should add the forms their grammar needs.

**Keep the JSON valid.**

- Save the file as **UTF-8**.
- Use double quotes only, never single quotes.
- No comma after the last entry.
- Keep one entry per line, in the same order as `en.json`, so changes are easy to review.

**Do not translate:** brand and product names (RJ Nexus, RJBuilder, OpenRouter, Laravel), technical terms such as API, URL, SQL, SEO, 2FA, WebP and CSV, file names, paths, code, and commands.

### Step 4: Pay attention to context

A short text can have several meanings. Before you translate, find where it is shown.

- **Words like "Post", "Open", "Draft", "Page", "Save" and "Name"** can be a noun or a verb. Check how they are used in the admin panel and choose the form that fits.
- **Buttons and menu items** have little space. Prefer short, common words.
- **Long words** (for example in German or Finnish) can overflow a button or a table column. Check the interface after translating.
- **Be consistent.** Always translate the same term the same way: Post, Page, Slug, Widget, Theme, Plugin, Dashboard, Media Library. Making a short list of your choices, a glossary, at the start of the work helps a lot.
- **Follow the rules of your language** for capital letters, quotation marks and spacing. For example, French puts a space before `:` and `?`, and Chinese and Japanese use full-width punctuation.
- **Keep a similar length.** A translation that is much longer than the English text often means the translation is too literal.
- **Choose one tone** (formal or informal) and keep it everywhere.

### Step 5: Check the file

Make sure the file is valid JSON:

```bash
jq empty lang/xx.json && echo OK
```

Find keys that are missing from your translation:

```bash
diff <(jq -r 'keys[]' lang/en.json | sort) <(jq -r 'keys[]' lang/xx.json | sort)
```

Find values that are still identical to English, which are probably not translated yet:

```bash
jq -r --slurpfile en lang/en.json 'to_entries[] | select(.value == $en[0][.key]) | .key' lang/xx.json
```

Check that every placeholder from a key is still present in its translation:

```bash
php -r '
$xx = json_decode(file_get_contents("lang/xx.json"), true);
foreach ($xx as $k => $v) {
    preg_match_all("/:[A-Za-z_]+/", $k, $m);
    foreach ($m[0] as $p) { if (!str_contains($v, $p)) echo $k, " => missing ", $p, PHP_EOL; }
}
'
```

### Step 6: See it in the system

1. Put the file into the `lang/` folder of a test installation. A language appears automatically in the system as soon as its file exists in that folder.
2. In the admin panel, open **Settings** and the language settings, then enable your language for the website and switch to it. See [Language Settings, Add Language & Translation](#translations).
3. Click through the main pages: dashboard, posts, pages, media library, settings, and the public website. Look for English text that is left behind, broken sentences and text that does not fit.

You can also work directly in the admin panel: the **Language → Translate** section lets you translate strings one by one and shows untranslated strings first. This is a convenient way to finish the last few missing texts.

---

## Flag and language name

- **Flag:** add an image named after the language code to [`public/images/flags/`](https://github.com/rj-nexus/rj-nexus/tree/main/public/images/flags), for example `nl_BE.svg`. Supported formats are `svg`, `png`, `jpg`, `jpeg` and `webp`. If there is no file, the language is shown without a flag.
- **Language name:** the system takes the name from the PHP locale data. If it shows the wrong name, a custom name can be set in the language settings.
- **Right-to-left languages:** if your language is written from right to left, mention it in your pull request so the maintainers can enable right-to-left rendering for it.

---

## Using AI for a first draft

You may use a translation tool or the built-in AI translation to create a first draft, but **a human must review every translation** before it is submitted. Machine translation often gets short interface texts wrong, ignores context, and breaks placeholders and HTML. Always run the checks above on the result.

---

## Before you open a pull request

- [ ] The installer file `installer/lang/xx.php` is complete and passes `php -l`
- [ ] The system file `lang/xx.json` has the same keys as `lang/en.json` and is valid JSON
- [ ] No text was left in English by mistake
- [ ] All placeholders (`:name`, `:count`), HTML and symbols are unchanged
- [ ] Both files are saved as UTF-8
- [ ] You clicked through the installer and the admin panel in your language
- [ ] The flag image is added (optional but recommended)

Then open a pull request with a short description that includes the language name, its code, and whether the translation is complete or partial. If you only translated a part, say which part.

---

## Reporting a translation problem

Found a wrong or missing translation in an existing language? Open an [issue](https://github.com/rj-nexus/rj-nexus/issues) and include:

- The language and its code.
- The file (`installer/lang/xx.php` or `lang/xx.json`).
- The key and the current text.
- Your suggested correction.

Questions are welcome in [GitHub Discussions](https://github.com/orgs/rj-nexus/discussions).
