**This feature is not yet implemented**

```
H::add_actions($post_type, $actions);
```

Add new Action buttons in Post listing.

**PARAMETERS**

`$post_type` (string)  
The post type which you want to place the actions on.

`$actions` (array)  
List of actions in `name => function` format.

```php
H::add_actions('post', array(
  'duplicate' => function($post_id) {
    ...
  }
));
```