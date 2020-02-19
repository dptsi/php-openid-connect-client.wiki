This scenario is used to open the application as another user, but the original user will still be recorded in the session data.

The following is an example of using this scenario:

## Native PHP ##
This is the example using pure PHP, you must check this scenario in all page of your app as your authentication logic

### check if logged in as other user ###
```php
<?php
session_start();
$impersonating = $_SESSION['global.auth.impersonating.access_token'];
```
`$impersonating` is `true` if user logged in as other user, otherwise is `false`.
And you 



### 

## Code Igniter ##

## Laravel ##

## Phalcon ##