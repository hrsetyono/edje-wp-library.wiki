## Register Route

```
H::register_GET_route( $path, $callback )
H::register_POST_route( $path, $callback )
```

NOTE: Must be used within `rest_api_init` action.

**$path** (string) - Relative path

**$callbac** - Function to run 

```
H::GET( $url, $params )
H::POST( $url, $data )
```

The `$url` can be a relative path if you have defined the base url in API_URL constant