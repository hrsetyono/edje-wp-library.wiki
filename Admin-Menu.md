### Remove Admin Menu

    H::remove_menu(array("Comments", "Media") );

Remove top-level Admin menus by specifying the title (case sensitive).

### Add Admin Menu

    H::add_menu($title, $args);

Add a new top-level Admin menu.

**PARAMETERS**

`$title` - The text that appear in the Menu.

`$args` - List:

- `slug` - The link that comes after `http://yoursite.com/wp-admin/...`

- `icon` - Icon names are listed here https://developer.wordpress.org/resource/dashicons/.

- `position` - Relative position for the menu. For example: "below Pages", will make this menu placed below Pages.

- `submenu` - List of links under this menu.

**EXAMPLES**

**Case**: To reduce mistake done by your client, Hide the *Pages* menu and replace it with the following:

```php
H::remove_menu(array("Pages") );

H::add_menu("Pages", array(
  "slug" => "post.php?post=10&action=edit", // direct link to a specific Edit page.
  "icon" => "dashicons-admin-home",
  "position" => "below Posts",
  "submenu" => array(
    "About" => "post.php?post=12&action=edit",
    "Contact Us" => "post.php?post=14&action=edit"
  )
));
```

![Edje WordPress - Customize Admin Menu Sidebar](http://cdn.setyono.net/edjewp/menu-custom.jpg)

## Add Admin Submenu

    H::add_submenu($parent_title, $args);

Add submenu to existing menu.

**EXAMPLE**

Instead of removing Pages like the example above, add shortcuts to its submenu:

```php
H::add_submenu("Pages", array(
  "About" => "post.php?post=12&action=edit",
  "Contact Us" => "post.php?post=14&action=edit"
))
```

![Edje WordPress - Customize Admin Submenu](http://cdn.setyono.net/edjewp/menu-add-submenu.jpg)