# Breadcrumb Dropdown Menu

Replaces Drupal's default breadcrumb builder with one that renders a configurable, priority-ordered menu trail, and adds a dropdown of sibling menu items at each breadcrumb level.

## Requirements

- Drupal 8.x
- PHP 7.0 or higher

This module was built for Drupal 8 (`core: '8.x'` in the `.info.yml`, no `core_version_requirement` key) and has not been updated for Drupal 9, 10, or 11 compatibility. Confirm compatibility before using on a newer Drupal core.

## Versions

### 8.x-1.x Branch

- **8.x-1.0.1**: Original Drupal 8 release (2017), last tagged version.

## Includes

- A custom breadcrumb builder (`BreadcrumbDropdownBuilder`) that replaces the core breadcrumb service, generating the trail from the first enabled menu (by weight) that contains a link matching the current route.
- A dropdown of sibling menu items rendered at each level of the breadcrumb trail, via a custom `breadcrumb--dropdown-menu.html.twig` template.
- Fallback breadcrumb resolution for node pages with no matching active trail: a "Parent Menu item" option added to the node type edit form, letting editors set a default menu parent per content type.
- Optional breadcrumb title truncation (character length configurable).
- An admin settings form (`/admin/config/user-interface/breadcrumb-dropdown-menu`) to enable/disable and reorder which menus are considered, and to set the title truncation length.

## Not using Composer

If you are not using composer, you can delete all unneeded files.

- composer.json

## Using Composer

If you are using composer to manage Drupal modules, make sure you add custom
location for this module to be downloaded to. You must add the installer types
line as well as the location for the module.

```json
  ...
  "installer-types": ["custom-drupal-module"],
  "installer-paths": {
    "web/core": ["type:drupal-core"],
    "web/modules/contrib/{$name}": ["type:drupal-module"],
    "web/modules/custom/{$name}": ["type:custom-drupal-module"],
    "web/profiles/contrib/{$name}": ["type:drupal-profile"],
    "web/themes/contrib/{$name}": ["type:drupal-theme"],
    "drush/contrib/{$name}": ["type:drupal-drush"]
  },
  ...
```

<br>
<br>
<br>

## Proudly developed @ Bluecadet

<p style="background-color: white; padding: 20px">
  <a href="https://www.bluecadet.com/"><img style="max-width: 50%; min-width: 300px; background: white; padding: 20px;" src="https://www.bluecadet.com/wp-content/themes/bluecadet-2018/images/logo/logo-bluecadet-black.svg" alt="Bluecadet"></a>
</p>
