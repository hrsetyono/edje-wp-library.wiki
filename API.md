> Since 3.3.0

## Register New API Endpoint

Must be used within `rest_api_init` action.

```php
H::register_GET_route( $path, $callback )
H::register_POST_route( $path, $callback )
```

**PARAMETERS**

- **$path** (string) - Relative path.

- **$callback** (callable) - Function to run when the API endpoint is called.

**EXAMPLE**

First, register the route inside `rest_api_init` action.

```php
add_action( 'rest_api_init', 'my_rest_api_init' );

function my_rest_api_init() {
  global $h_api_namespace;

  $h_api_namespace = 'my/v1'; // all routes registered below will use this namespace

  H::register_GET_route( '/sample-get/:id', 'my_sample_get' ); // your endpoint is https://your-site.com/wp-json/my/v1/sample-get/:id
  H::register_POST_route( '/sample-post/:id', 'my_sample_post' );

  $h_api_namespace = 'my/v2'; // change namespace
  H::register_GET_route( '/sample-get/:id', 'my_sample_get_v2' );
}
```

The colon notation (`:id`) is a parameter that you can use in the callback.

Then, implement the callback functions:

```php
function my_sample_get( $params ) {
  $id = $params['id'];
  // ...

  $response = [ 'message' => 'Success' ];
  return $response;
}

function my_sample_post( $request ) {
  $params = $request->get_params(); // get the posted data
  // ...

  $response = [ 'message' => 'Success' ];
  return $response;
}
```

## API Request

```
H::GET( $url, <$params> )
H::POST( $url, <$params> )
```

**PARAMETERS**

- **$url** (string) - Full URL or relative path (see example below)

- **$params** (array, optional) - Extra data

**EXAMPLE**

```php
$result = H::GET( 'https://your-site.com/wp-json/wp/v1/sample-get/322' );
```

If most of your endpoints are from the same site, define a constant called API_URL. Now you can pass in only the relative path

```php
// wp-config.php
...
define( 'API_URL', 'https://your-site.com/wp-json/wp/v1' );
```

```php
$result = H::GET( '/sample-get/322' );

H::POST( '/sample-post/322', [
  'name' => 'hrsetyono',
  'website' => 'pixelstudio.id'
] );
```