After you've taken Wireframe Theme for a test drive, you'll want to re-brand parts of the theme. You can easily do this by spending a short period of time renaming prefixes, titles, functions, constants, etc. Please remember to keep all original authors, copyright, attribution and GPL notices in place.

## Search and Replace
We recommend you perform a precise **case-sensitive search & replace** for text such as:
* _Wireframe Theme_
* _WIREFRAME_THEME_
* _wireframe-theme_
* _wireframe_theme_
* etc.

## Folders
There is 1 primary theme folder called, `wireframe-theme`. Inside the primary folder there are 2 sub-folders: `wireframe_client` and `wireframe_dev`.

## Files
Inside your primary `wireframe-theme` folder, you'll find standard WordPress template files with familiar names, e.g. `style.css`, `functions.php`, `404.php`, `archive.php`, `header.php`, `footer.php`, `page.php`, `sidebar.php`, `single.php`, etc. Generally, the only file names you should rename are files with `wireframe` in the name.

## Paths
If you use a folder name other than `wireframe-theme`, then you must change the path to your class files or recompile Composer with: `$ composer dump-autoload -o`.

## Constants
If you rename folders or files (during your re-branding phase), don't forget to update paths in your dependencies (_CSS & JS files, etc_). You should use constants as much as possible, so you're not re-writing too many strings manually.