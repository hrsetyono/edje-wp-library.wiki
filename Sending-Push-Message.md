    H::send_push( $payload, <$target> );

## Parameters

`$payload` (string / array) - The message to send.

- You can send whatever you want, your App is the one who handles what to show as notification.

`$target` (string / int) - *Optional* - Topic or User ID. It will send the message only to that target (Default: send to everyone).

- [Read this](Setup-Your-App) to learn how to set Topic and User ID.

## Example

Send a push message after publishing a Post:

```php
add_action( 'publish_post', 'after_publish_notify_users', 10, 2 );

function after_publish_notify_users( $id, $post ) {
  $payload = array(
    'title' => $post->post_title,
    'body' => $post->post_excerpt,
  );
  H::send_push( $payload );
}
```

Or if you only want to send to Author of the post: (only works if the Author already allow subscription)

```php
...
H::send_push( $payload, $post->post_author );
...
```