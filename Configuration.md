Wireframe Theme is pre-configured with default data for the most common use cases. Most of the heavy lifting is performed with Wireframe Theme's objects. The quickest way to get up-and-running with Wireframe Theme is to simply adjust each config file to suit your needs.

## Config Files

* [config-admin.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-admin.php)
* [config-constants.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-constants)
* [config-customizer.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-customizer)
* [config-editor.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-editor)
* [config-features.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-features)
* [config-language.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-language)
* [config-navigation.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-navigation)
* [config-notices.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-notices)
* [config-ui.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-ui)
* [config-widgets.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-widgets)

## Function Reference

* [wireframe_theme_config_admin()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_admin)
* [wireframe_theme_config_customizer()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_customizer)
* [wireframe_theme_config_editor()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_editor)
* [wireframe_theme_config_features()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_features)
* [wireframe_theme_config_language()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_language)
* [wireframe_theme_config_navigation()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_navigation)
* [wireframe_theme_config_notices()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_notices)
* [wireframe_theme_config_ui()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_ui)
* [wireframe_theme_config_widgets()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_widgets)

### wireframe_theme_config_admin()
This function returns config data for the [Module_Admin](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/module/admin/module-admin.php) object.

**$wired** (bool) Description.<br>
**$prefix** (string) Description.<br>
**$actions** (array) Description.<br>
**$filters** (array) Description.<br>
**$styles** (array) Description.<br>
**$scripts** (array) Description.<br>
**$mediamodal** (bool) Description.<br>
**$enqueue** (object) Description.<br>
**$theme_page** (array) Description.<br>
**$menu_pages** (array) Description.<br>
**$submenu_pages** (array) Description.<br>
**return** (array) Description.<br>

```php
function wireframe_theme_config_admin() {
	$wired         = true
	$prefix        = 'wireframe_theme';
	$actions       = array();
	$filters       = array();
	$styles        = array();
	$scripts       = array();
	return array(
		'wired'         => $wired,
		'prefix'        => $prefix,
		'actions'       => $actions,
		'filters'       => $filters,
	);
}
```
See: config-customizer

[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### wireframe_theme_config_customizer()
This function returns config data for the [Module_Customizer](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/module/admin/module-customizer) object.

**$wired** (bool) Description.<br>
**$prefix** (string) Description.<br>
**$actions** (array) Description.<br>
**$filters** (array) Description.<br>
**$styles** (array) Description.<br>
**$scripts** (array) Description.<br>
**return** (array) Description.<br>

```php
function wireframe_theme_config_customizer() {
	$wired         = true
	$prefix        = 'wireframe_theme';
	$actions       = array();
	$filters       = array();
	$styles        = array();
	$scripts       = array();
	return array(
		'wired'         => $wired,
		'prefix'        => $prefix,
		'actions'       => $actions,
		'filters'       => $filters,
		'enqueue'       => $enqueue,
		'theme_page'    => $theme_page,
		'menu_pages'    => $menu_pages,
		'submenu_pages' => $submenu_pages,
	);
}
```
See: config-admin.php

[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### config-editor.php
Description

```php
Code
```
[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### config-features.php
Description

```php
Code
```
[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### config-language.php
Description

```php
Code
```
[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### config-navigation.php
Description

```php
Code
```
[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### config-notices.php
Description

```php
Code
```
[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### config-ui.php
Description

```php
Code
```
[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### config-widgets.php
Description

```php
Code
```
[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)