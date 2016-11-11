We automatically added [Schema data](https://developers.google.com/search/docs/guides/intro-structured-data) to all Posts and Products (WooCommerce) to improve SEO.

You can add your own Custom Post Type with a filter:

```php
add_filter('h_seo_microdata', 'my_seo_microdata');

function my_seo_microdata($post_types) {
  /*
    @param array $schema - Default schema, contains @context, name, url, image
    @param array $post - current WP Post object
  */
  $post_types['event'] = function($schema, $post) {
    $addon = array(
      '@type' => 'Event',
      'startDate' => $post->post_date
    );
    
    // merge the extra data with default one
    return array_merge($schema, $addon);
  }
  
  return $post_types;
}
```