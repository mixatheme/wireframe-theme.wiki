Wireframe Theme is pre-configured with default data for the most common use cases. Most of the heavy lifting is performed with Wireframe Theme's objects. The quickest way to get up-and-running with Wireframe Theme is to simply adjust each config file to suit your needs.

## Config Files

* [config-admin.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-admin.php)
* [config-constants.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-constants.php)
* [config-customizer.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-customizer.php)
* [config-editor.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-editor.php)
* [config-features.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-features.php)
* [config-language.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-language.php)
* [config-navigation.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-navigation.php)
* [config-notices.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-notices.php)
* [config-ui.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-ui.php)
* [config-widgets.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-widgets.php)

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

**Parameters**

| Parameter     | Type          | Description                             |
| ------------- | ------------- | --------------------------------------- |
| None          | None          | This function does not have parameters. |

**Arguments**

| Variable           | Type     | Description  |
| ------------------ | -------- | ------------ |
| **$wired**         | (bool)   | Description. |
| **$prefix**        | (string) | Description. |
| **$actions**       | (array)  | Description. |
| **$filters**       | (array)  | Description. |
| **$styles**        | (array)  | Description. |
| **$scripts**       | (array)  | Description. |
| **$mediamodal**    | (bool)   | Description. |
| **$enqueue**       | (object) | Description. |
| **$theme_page**    | (array)  | Description. |
| **$menu_pages**    | (array)  | Description. |
| **$submenu_pages** | (array)  | Description. |

**Return**

| Return     | Type    | Description  |
| ---------- | ------- | ------------ |
| **return** | (array) | Description. |

**Examples**

```php
Code
```

**See**

* [wireframe.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe.php)
* [Module_Admin](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/module/admin/module-admin.php)

**Source**

* [config-admin.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-admin.php)

[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#function-reference)

---

### wireframe_theme_config_customizer()
This function returns config data for the [Module_Customizer](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/module/customizer/module-customizer.php) object.

**Parameters**

| Parameter     | Type          | Description                             |
| ------------- | ------------- | --------------------------------------- |
| None          | None          | This function does not have parameters. |

**Arguments**

| Variable     | Type     | Description  |
| ------------ | -------- | ------------ |
| **$wired**   | (bool)   | Description. |
| **$prefix**  | (string) | Description. |
| **$actions** | (array)  | Description. |
| **$filters** | (array)  | Description. |
| **$styles**  | (array)  | Description. |
| **$scripts** | (array)  | Description. |
| **$settings** | (array)  | Description. |
| **$partials** | (array)  | Description. |
| **$controls** | (array)  | Description. |
| **$panels** | (array)  | Description. |
| **$sections** | (array)  | Description. |
| **$enqueue** | (array)  | Description. |
| **$inline** | (array)  | Description. |

**Return**

| Return     | Type    | Description  |
| ---------- | ------- | ------------ |
| **return** | (array) | Description. |

**Examples**

```php
Code
```

**See**

* [wireframe.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe.php)
* [Module_Customizer](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/module/customizer/module-customizer.php)

**Source**

* [config-customizer.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-customizer.php)

[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#function-reference)

---

### wireframe_theme_config_editor()
This function returns config data for the [Module_Editor](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/module/editor/module-editor.php) object.

**Parameters**

| Parameter     | Type          | Description                             |
| ------------- | ------------- | --------------------------------------- |
| None          | None          | This function does not have parameters. |

**Arguments**

| Variable     | Type     | Description  |
| ------------ | -------- | ------------ |
| **$wired**   | (bool)   | Description. |
| **$prefix**  | (string) | Description. |
| **$actions** | (array)  | Description. |
| **$filters** | (array)  | Description. |

**Return**

| Return     | Type    | Description  |
| ---------- | ------- | ------------ |
| **return** | (array) | Description. |

**Examples**

```php
Code
```

**See**

* [wireframe.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe.php)
* [Module_Editor](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/module/editor/module-editor.php)

**Source**

* [config-customizer.php](https://github.com/mixatheme/wireframe-theme/blob/master/wireframe_dev/wireframe/config/config-editor.php)

[Top](https://github.com/mixatheme/wireframe-theme/wiki/Configuration#function-reference)

