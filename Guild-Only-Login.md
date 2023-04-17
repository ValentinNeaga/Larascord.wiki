>⚠️ The user will be allowed to log in if they are in **any** of the guild IDs listed in `guilds`.

# About Guild-Only Login
This setting allows users to login into the application only if they are a member of specific guilds (servers).

# Enabling Guild-Only Login
This setting can be enabled in `config/larascord.php`:
```php
<?php

return [
    /*
    |--------------------------------------------------------------------------
    | Guild-Only Login
    |--------------------------------------------------------------------------
    |
    | This setting allows users to use the application only if they are a member
    | of specific guilds.
    |
    */

    'guild_only' => false,
    'guilds' => [],
];
```

# Don't see this option in `config/larascord.php`?
Updating Larascord and republishing the configuration will fix this issue.
```bash
$ composer update
```
>⚠️ This will overwrite your current configuration.
```bash
$ php artisan larascord:publish --force
```