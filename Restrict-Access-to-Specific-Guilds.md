# About Restrict Access to Specific Guilds
This setting allows users to login into the application only if they are a member of specific guilds (servers).

# Enabling Restrict Access to Specific Guilds 
This feature can be enabled in `config/larascord.php`. Providing any guild id in `guilds` will enable this feature:
```php
<?php

/*
|--------------------------------------------------------------------------
| Restrict Access to Specific Guilds
|--------------------------------------------------------------------------
|
| This option restricts access to the application to users who are members
| of specific Discord guilds. Users who are not members of the specified
| guilds will not be able to use the application.
|
*/

'guilds' => [],
```

## Restrict Access to Specific Guilds - Strict Mode
Enabling this option will require the user to be a member of ALL the aforementioned guilds. If this option is disabled, the user will only need to be a member of at least ONE of the guilds.
```php
<?php

/*
|--------------------------------------------------------------------------
| Restrict Access to Specific Guilds - Strict Mode
|--------------------------------------------------------------------------
|
| Enabling this option will require the user to be a member of ALL the
| aforementioned guilds. If this option is disabled, the user will
| only need to be a member of at least ONE of the guilds.
|
*/

'guilds_strict' => false,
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