## Register New API Endpoint

Must be used within `rest_api_init` action.

```php
H::register_GET_route( $path, $callback, <$namespace> )
H::register_POST_route( $path, $callback, <$namespace> )
```

**PARAMETERS**

- **$path** (string) - Relative path.

- **$callback** (callable) - Function to run when the API endpoint is called.

- **$namespace** (string, optional) - API namespace. If empty, it uses the global value `$h_api_namespace`.

**EXAMPLE**

First, register the route inside `rest_api_init` action. You can define parameter using colon (`:`) like shown below:

```php
add_action( 'rest_api_init', 'my_rest_api_init' );

function my_rest_api_init() {
  global $h_api_namespace;

  $h_api_namespace = 'my/v1'; // #1
  H::register_GET_route( 'sample-get/:id', 'my_sample_get' ); // #2
  H::register_POST_route( 'sample-post/:id', 'my_sample_post' );
}
```

Explanation:

`#1` - 

`#2` - 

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