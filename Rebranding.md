After you've taken Wireframe Theme for a test drive, you'll want to re-brand parts of the theme. You can easily do this by spending a short period of time renaming prefixes, titles, functions, constants, etc. Please remember to keep all original authors, copyright, attribution and GPL notices in place.

## Search and Replace
We recommend you perform a precise **case-sensitive search & replace** for text such as:
* _Wireframe Theme_
* _WIREFRAME_THEME_
* _wireframe-theme_
* _wireframe_theme_
* etc.

## Paths
If you use a folder name other than `wireframe-theme`, then you must load your class files individually or recompile Composer with: `$ composer dump-autoload -o`.

## Constants |
| If you rename folders or files (during your re-branding phase), don't forget to update paths in your dependencies (_CSS & JS files, etc_). You should use constants as much as possible, so you're not re-writing too many strings manually.