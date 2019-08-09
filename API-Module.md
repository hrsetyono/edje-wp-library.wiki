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

  $h_api_namespace = 'my/v1';                                  // #1
  H::register_GET_route( '/sample-get/:id', 'my_sample_get' ); // #2
  H::register_POST_route( '/sample-post/:id', 'my_sample_post' );

  $h_api_namespace = 'my/v2';                                  // #3
  H::register_GET_route( '/sample-get/:id', 'my_sample_get_v2' );
}
```

Explanation:

1. Assign API namespace. All the routes registered below will use this namespace.

2. Register a new endpoint at `https://your-site.com/wp-json/my/v1/sample-get/:id`.  
  
    The colon notation (`:id`) means it's a flexible spot that you can access in the callback.

3. Example of changing namespace.

Then, implement the callback functions:

```php
function my_sample_get( $params ) {
  $id = $params['id'];
  // do something...
  return $id;
}

function my_sample_post( $request ) {
  $params = $request->get_params(); // get the posted data
  // do something...
  return $params;
}
```

## API Request

```
H::GET( $url, $params )
H::POST( $url, $data )
```

The `$url` can be a relative path if you have defined the base url in API_URL constant