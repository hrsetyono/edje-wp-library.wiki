## Recommended Tutorial by Google

- [Progressive Web App](https://www.udacity.com/course/intro-to-progressive-web-apps--ud811)
- [Codelab Push Notification](https://developers.google.com/web/fundamentals/codelabs/push-notifications/)
- [Offline Web App](https://www.udacity.com/course/offline-web-applications--ud899)

This guide will be based on Codelab tutorial. Visit here to see [their code](https://github.com/GoogleChromeLabs/web-push-codelab).

## Setup

First, take a look at this [line](https://github.com/GoogleChromeLabs/web-push-codelab/blob/master/completed/08-push-subscription-change/scripts/main.js#L64). That's the function called whenever we subscribe a client. This is where we set our connection to our WordPress server.

```js
function updateSubscriptionOnServer( subscription ) {
  if( !subscription ) { return false; }

  var body = JSON.stringify( subscription );

  fetch( 'https://yoursite.com/wp-json/h/v0/subscribe_push', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json; charset=utf-8',
    },
    body: body,
  });
}
```

If you want to add Topic to categorize the subscriber, do it before fetching:

```js
...
var body = JSON.stringify( subscription );
body.topic = 'vip';
...
```

Same goes with User ID if you're using the [Authentication API](https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/) for your app:

```js
...
var body = JSON.stringify( subscription );
body.user_id = userId; // you should easily get this after logging in
...
```