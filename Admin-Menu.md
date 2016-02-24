### Remove Admin Menu

    H::remove_menu(array('Comments', 'Media') );

Remove top-level Admin menus by specifying the title (case sensitive).

### Add Admin Menu

    H::add_menu($title, $args);

Add a new top-level Admin menu.

**PARAMETERS**

`$title` (string)  
The text that appear in the Menu.

`$args` (array)  
Available list are:

- `slug` (string)  
The URL that comes after *yoursite.com/wp-admin/...*.

- `icon` (string)  
Icon names are listed [here](https://developer.wordpress.org/resource/dashicons/).

- `position` (string)  
Relative position of this menu. The keyword is *below / above* followed by an existing menu title. For example: "below Pages".

- `submenu` (array)  
List of links under this menu. It uses key-value pair format title-slug.

- `counter` (function)  
Function that returns an integer. It is shown as circled number besides the menu title.

**EXAMPLES**

To reduce mistake done by your client, Hide the *Pages* menu and replace it with the following:

```php
H::remove_menu(array('Pages') );

H::add_menu('Home', array(
  'slug' => 'post.php?post=10&action=edit', // direct link to a specific Edit page.
  'icon' => 'dashicons-admin-home',
  'position' => 'below Posts',
  'submenu' => array(
    'About' => 'post.php?post=12&action=edit',
    'Contact Us' => 'post.php?post=14&action=edit'
  ),
  'counter' => function() {
    return 5; // doesn't have any meaning, for showing only
  }
));
```

![Edje WordPress - Customize Admin Menu Sidebar](http://cdn.setyono.net/edjewp/menu-fully-custom.jpg)

## Add Admin Submenu

    H::add_submenu($parent_title, $args);

Add submenu to existing top-level menu.

**EXAMPLE**

Instead of removing Pages like the example above, add shortcuts to its submenu:

```php
H::add_submenu('Pages', array(
  'About' => 'post.php?post=12&action=edit',
  'Contact Us' => 'post.php?post=14&action=edit'
))
```

![Edje WordPress - Customize Admin Submenu](http://cdn.setyono.net/edjewp/menu-add-submenu.jpg)

## Add Menu Counter

    H::add_menu_counter($title, $function);

Add a number counter to existing top-level menu.

**EXAMPLE**

Add number of Post still in Draft besides the menu title.

```php
H::add_menu_counter('Posts', 'count_draft_posts');

function count_draft_posts() {
  $posts = Timber::get_posts(array(
    'post_type' => 'post',
    'post_status' => 'draft'
  ));
  return count($posts);
}
```

![Edje WordPress - Add Number counter on Admin Menu](http://cdn.setyono.net/edjewp/menu-counter.jpg)