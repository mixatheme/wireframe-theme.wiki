After you've extended Wireframe Theme, you'll want to re-brand your theme. You can easily do this by spending a short amount of time renaming prefixes, titles, functions, constants, files, folders, etc. Please remember to keep all original authors, copyright, attribution and GPL notices in place.

## Search and Replace
We recommend you perform a precise **case-sensitive search & replace** for strings such as:
* _Wireframe Theme_
* _WIREFRAME_THEME_
* _wireframe-theme_
* _wireframe_theme_
* etc.

## Constants
If you rename folders or files during your re-branding phase, don't forget to update paths in your dependencies (_CSS, JS files, etc_). You should use constants as much as possible, so you're not repeating too many strings manually.

## Structure
If you rename any folders, then you must change the path to your dependencies. If you use Composer for autoloading, you must also recompile Composer with: `$ composer dump-autoload -o`.

* :open_file_folder: `wp-content` (or equivalent)
    * :open_file_folder: `themes`
        * :open_file_folder: [wireframe](https://github.com/mixatheme/wireframe-theme)
            * :open_file_folder: [wireframe_client](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client)
                * :file_folder: [css](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/css)
                * :file_folder: [img](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/img)
                * :file_folder: [js](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/js)
                * :file_folder: [lang](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/lang)
                * :file_folder: [tpl](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_client/tpl)
            * :open_file_folder: [wireframe_dev](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev)
                * :file_folder: [scripts](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/scripts)
                * :file_folder: [scss](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/scss)
                * :file_folder: [vendor](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/vendor)
                * :file_folder: [wireframe](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/wireframe)

### wireframe_client
The `wireframe_client` folder holds Wireframe Themes's compiled font-end assets. This area is intended for End-Users, also commonly referred to as the "_front-end_" presentation layer. Although anyone can modify these files to their liking, it is strongly recommended that Developers, Teams and Theme Shops instruct Users/Customers to **install a Child Theme and only modify Child Theme files**.

* _wireframe_client/css_ - Holds compiled CSS assets.
* _wireframe_client/img_ - Holds image assets.
* _wireframe_client/js_ - Holds compiled JS assets
* _wireframe_client/lang_ - Holds compiled MO assets.
* _wireframe_client/tpl_ - Holds template parts for template files.

### wireframe_dev
The `wireframe_dev` folder holds Wireframe Theme's source files. This area is only intended for Developers and is also commonly known as a "_src_" directory. Developers will make any modifications they need, then recompile or process files as per needed. All pre-processed files should process into the `wireframe_client` directory for front-end consumption. Developers, Teams and Theme Shops should instruct their **Users/Customers to never modify these files**.

* _wireframe_dev/scripts_ - Holds JavaScript files to be processed.
* _wireframe_dev/scss_ - Holds SASS files to be processed.
* _wireframe_dev/vendor_ - Holds Composer files for autoloading class files.
* _wireframe_dev/wireframe_ - Holds all the Wireframe base classes and modules.
