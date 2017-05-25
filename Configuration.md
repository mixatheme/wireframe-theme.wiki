Wireframe Theme is pre-configured with default data for the most common use cases. Most of the heavy lifting is performed with Wireframe Theme's objects. The quickest way to get up-and-running with Wireframe Theme is to simply adjust each config file to suit your needs.

## Config Files

* [config-admin.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_admin)
* [config-constants.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-constantsphp)
* [config-customizer.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-customizerphp)
* [config-editor.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-editorphp)
* [config-features.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-featuresphp)
* [config-language.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-languagephp)
* [config-navigation.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-navigationphp)
* [config-notices.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-noticesphp)
* [config-ui.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-uiphp)
* [config-widgets.php](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-widgetsphp)

## Function Reference

* [wireframe_theme_config_admin()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_admin)
* [wireframe_theme_config_customizer()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_customizer)
* * [wireframe_theme_config_editor()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_editor)
* * [wireframe_theme_config_features()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_features)
* * [wireframe_theme_config_language()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_language)
* * [wireframe_theme_config_navigation()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_navigation)
* * [wireframe_theme_config_notices()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_notices)
* * [wireframe_theme_config_ui()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_ui)
* * [wireframe_theme_config_widgets()](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#wireframe_theme_config_widgets)

### wireframe_theme_config_admin()
This function returns config data for the Module_Admin object.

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
	$mediamodal    = false
	$enqueue       = new Core_Enqueue( $prefix, $styles, $scripts, $mediamodal );
	$theme_page    = array();
	$menu_pages    = array();
	$submenu_pages = array();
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

### config-constants.php
Description

```php
Code
```
[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#config-files)

### config-customizer.php
Description

```php
Code
```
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