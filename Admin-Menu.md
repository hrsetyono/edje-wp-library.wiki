### Remove Admin Menu

    H::remove_menu(array("Comments", "Media") );

Remove top-level Admin menus by specifying the title (case sensitive).

### Add Admin Menu

    H::add_menu($title, $args);

Add a new top-level Admin menu.

**PARAMETERS**

- `slug` - The link that comes after `http://yoursite.com/wp-admin/...`

- `icon` - Icon names are listed here https://developer.wordpress.org/resource/dashicons/.

- `position` - Placement for the new menu. Keywords are: **below**, **above**, or **inside**.

- `submenu` - List of links under this menu.

**EXAMPLES**

To reduce mistake done by your client, Hide the *Pages* menu and replace it with the following:

```php
H::remove_menu(array("Pages") );

H::add_menu("Home", array(
  "slug" => "post.php?post=10&action=edit", // the direct link to edit page
  "icon" => "dashicons-admin-home",
  "position" => "below Posts",
  "submenu" => array(
    "About" => "post.php?post=12&action=edit",
    "Contact Us" => "post.php?post=14&action=edit"
  )
));
```


H::add_menu()