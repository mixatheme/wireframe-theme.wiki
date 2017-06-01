After you've extended Wireframe Theme, you'll want to re-brand your theme. You can easily do this by spending a short amount of time renaming prefixes, titles, functions, constants, files, folders, etc. Please remember to keep all original authors, copyright, attribution and GPL notices in place.

## Search and Replace
We recommend you perform a precise **case-sensitive search & replace** for strings such as:
* _Wireframe Theme_
* _WIREFRAME_THEME_
* _wireframe-theme_
* _wireframe_theme_
* _wireframe_cfg_
* _wireframe_dev_
* _wireframe_usr_
* _etc._

## Constants
If you rename folders or files during your re-branding phase, don't forget to update paths in your dependencies (_CSS, JS files, etc_). You should use constants as much as possible, so you're not repeating too many strings manually.

## Structure
If you rename any folders, then you must change the path to your dependencies. If you use Composer for autoloading, you must also recompile Composer with: `$ composer dump-autoload -o`.

* :open_file_folder: `wp-content` (or equivalent)
    * :open_file_folder: `themes`
        * :open_file_folder: [wireframe-theme](https://github.com/mixatheme/wireframe-theme)
            * :open_file_folder: [wireframe_cfg](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_cfg)
            * :open_file_folder: [wireframe_dev](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev)
                * :file_folder: [scripts](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/scripts)
                * :file_folder: [scss](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/scss)
                * :file_folder: [vendor](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/vendor)
                * :file_folder: [wireframe](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_dev/wireframe)
            * :open_file_folder: [wireframe_usr](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_usr)
                * :file_folder: [css](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_usr/css)
                * :file_folder: [img](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_usr/img)
                * :file_folder: [js](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_usr/js)
                * :file_folder: [lang](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_usr/lang)
                * :file_folder: [tpl](https://github.com/mixatheme/wireframe-theme/tree/master/wireframe_usr/tpl)

### wireframe_cfg
The `wireframe_cfg` folder holds Wireframe Themes's configuration files. This area is intended for both Developers and End-Users. These configs were moved to their own folder because most people will only need to modify these files.

### wireframe_dev
The `wireframe_dev` folder holds Wireframe Theme's source files. This area is only intended for Developers. Developers make any modifications they need, then compile or process files. All pre-processed files should process into the `wireframe_usr` directory for front-end consumption. Developers, Teams and Theme Shops should instruct their **Users/Customers to never modify these files**.

* _wireframe_dev/scripts_ - Holds JavaScript files to be processed.
* _wireframe_dev/scss_ - Holds SASS files to be processed.
* _wireframe_dev/vendor_ - Holds Composer files for autoloading classes.
* _wireframe_dev/wireframe_ - Holds the Wireframe API.

### wireframe_usr
The `wireframe_usr` folder holds Wireframe Themes's font-end assets. This area is intended for End-Users. It is highly advised that Developers, Teams and Theme Shops instruct Users/Customers to **install a Child Theme and only modify Child Theme files**.

* _wireframe_usr/css_ - Holds compiled CSS assets.
* _wireframe_usr/img_ - Holds image assets.
* _wireframe_usr/js_ - Holds compiled JS assets
* _wireframe_usr/lang_ - Holds compiled MO translation files.
* _wireframe_usr/tpl_ - Holds template parts for template files.
