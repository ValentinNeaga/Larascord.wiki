<hr>

# ⚠️ Events were deprecated after version [4.1.3](https://github.com/JakyeRU/Larascord/releases/tag/v4.1.3) ⚠️
## Events were deprecated after version 4.1.3 in favour of [Model Observers](https://laravel.com/docs/master/eloquent#observers).

<hr>

# Event Location
Larascord's events are created in `App\Events` during installation.

# Listening
To listen to Larascord's events you will have to create a `Listener` using the following command:
```php
php artisan make:listener ListenerName --event=EventName
```

Example:
```php
php artisan make:listener UserCreated --event=UserWasCreated
```

Then you will have to register the listener mappings in `App\Providers\EventListenerProvider` in the `$listen` property.

Example:
```php
/**
 * The event to listener mappings for the application.
 *
 * @var array<class-string, array<int, class-string>>
 */
protected $listen = [
    Registered::class => [
        SendEmailVerificationNotification::class,
    ],

    UserWasCreated::class => [
        UserCreated::class
    ]
];
```

Now the `handle` method of `UserCreated` listener will be executed every time a new user is created.
```php
<?php

namespace App\Listeners;

use App\Events\UserWasCreated;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Support\Facades\Log;

class UserCreated
{
    /**
     * Create the event listener.
     *
     * @return void
     */
    public function __construct()
    {
        //
    }

    /**
     * Handle the event.
     *
     * @param  \App\Events\UserWasCreated  $event
     * @return void
     */
    public function handle(UserWasCreated $event)
    {
        Log::info('User was created: ' . $event->user->username);
    }
}
```