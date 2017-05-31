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

* :open_file_folder: `wp-content` (or equivalent)
    * :open_file_folder: `themes`
        * :open_file_folder: [wireframe](https://github.com/mixatheme/wireframe-theme)
            * :open_file_folder: [wireframe_client](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client)
                * :file_folder: [css](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/css)
                * :file_folder: [docs](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/docs)
                * :file_folder: [fonts](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/fonts)
                * :file_folder: [images](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/images)
                * :file_folder: [js](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/js)
                * :file_folder: [languages](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/languages)
            * :open_file_folder: [wireframe_dev](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev)
                * :file_folder: [classes](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/classes)
                * :file_folder: [helpers](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/helpers)
                * :file_folder: [modules](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/modules)
                * :file_folder: [scripts](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/scripts)
                * :file_folder: [scss](https://github.com/mixatheme/Wireframe/tree/master/wireframe_dev/scss)
                * :file_folder: [template-parts](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/template-parts)
                * :file_folder: [vendor](https://github.com/mixatheme/Wireframe/tree/master/wireframe_dev/vendor)
                * :file_folder: [wpcs](https://github.com/mixatheme/Wireframe/tree/master/wireframe_dev/wpcs)

#### wireframe_client
The `wireframe_client` folder holds Wireframe's compiled font-end assets. This area is intended for End-Users, also commonly referred to as a "_dist_" directory. Although anyone can modify these files to their liking, it is strongly recommended that Developers, Teams and Theme Shops instruct Users/Customers to **install a Child Theme and only modify Child Theme files**.

_Structure:_
* :open_file_folder: `wireframe_client`
    * :file_folder: `css`
    * :file_folder: `docs`
    * :file_folder: `fonts`
    * :file_folder: `images`
    * :file_folder: `js`
    * :file_folder: `languages`

_Constants:_
* `WIREFRAME_CLIENT_DIR`
* `WIREFRAME_CLIENT_CSS`
* `WIREFRAME_CLIENT_FONTS`
* `WIREFRAME_CLIENT_IMG`
* `WIREFRAME_CLIENT_JS`
* `WIREFRAME_CLIENT_LANG`
* `WIREFRAME_TPL`

#### wireframe_dev
The `wireframe_dev` folder holds Wireframe's classes, functions, modules, sass, etc. This area is only intended for Developers and is also commonly known as a "_src_" directory. Developers will make any modifications they need, then recompile or pre-process files as per needed. All processed files should then be mapped to the `wireframe_client` directory for front-end output. Developers, Teams and Theme Shops should instruct their **Users/Customers to never modify these files**.

_Structure:_
* :open_file_folder: `wireframe_dev`
    * :file_folder: `classes`
    * :file_folder: `helpers`
    * :file_folder: `modules`
    * :file_folder: `scripts`
    * :file_folder: `scss`
    * :file_folder: `template-parts`
    * :file_folder: `vendor`
    * :file_folder: `wpcs`

_Constants:_
* `WIREFRAME_DEV`

## Constants
If you rename folders or files (during your re-branding phase), don't forget to update paths in your dependencies (_CSS & JS files, etc_). You should use constants as much as possible, so you're not re-writing too many strings manually.