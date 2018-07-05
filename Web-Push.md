*(since 0.9.0)*

### NOTICE: You need to install [WP-EDJE-WEB-PUSH](https://github.com/hrsetyono/wp-edje-web-push) Plugin to use this feature.

-----

Turn your WordPress installation into Web Push server.

This add-on **DOES NOT** turn your WordPress front-end to allow Push Messaging. It's here to complement Mobile / Web Apps that are pulling data from your WordPress.

## Requirement

- PHP version 7.0+
- WP Edje 0.9.0+
- WordPress version 4.9.6+

## Setup Push Server

1. Register at [Firebase](https://firebase.google.com/) which is a service that can relay our messaging.
1. Create a project, name it anything.
1. Go to "Project Setting" by clicking the gear-icon at the sidebar.
1. Go to "Cloud Messaging" tab, scroll down to see "Web configuration".
1. You will see a Key pair there. That's your **FCM_PUBLIC_KEY**.
1. Hover the key and click the triple-dot menu, click "Show private key". That's your **FCM_PRIVATE_KEY**.

## Setup PHP Server

You need to create Environment variables for FCM_PUBLIC_KEY and FCM_PRIVATE_KEY.

The method depends on the hosting. Go ask the support team on how to do it. I'm using Webfaction host and [here's how](https://community.webfaction.com/questions/21709/how-do-you-set-environment-variable-in-php).

**LOCAL TESTING**

In Windows using WAMP or XAMPP, you need to create Virtual Host and then open `httpd-vhost.conf` (in WAMP, it's found in `/bin/apache/apache.XXX/conf/extra/...`).

Then add `SetEnv VAR_NAME value` in the virtual host you're using like below AND Restart your server.

```
<VirtualHost *:80>
  ServerName mysite.test
  DocumentRoot "c:/users/your_name/documents/mysite"
  <Directory  "c:/users/your_name/documents/mysite/">
    Options Indexes FollowSymLinks MultiViews
    AllowOverride All
    Require local
  </Directory>

  SetEnv FCM_PUBLIC_KEY abcdefg123456abcdefg123456
  SetEnv FCM_PRIVATE_KEY 123456abcdefg
</VirtualHost>
```

To test whether the variable is set or not, simply add:

```php
// inside functions.php

var_dump( getenv('FCM_PUBLIC_KEY') );
```

If it returns `false`, it's not set yet.

-----

### Read Next

1. [Setup your App](Setup-Your-App)
1. [Sending Push Message](Sending-Push-Message)
