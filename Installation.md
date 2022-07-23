# Discord
## Create a new Discord application (skip if you already have one)
* Go to [Discord Developer Portal](https://discord.com/developers/applications) and press the `New Application` button.
* Choose a name for your application and press the `Create` button.

## Create a new OAuth2 redirect for your application
* Go to the `OAuth2` tab of your application and press the `Add Redirect` button.
  * The redirect URL should be your application's callback URL.
    * Example:
      * `http://localhost:8000/larascord/callback`
      * `https://myapplication.com/larascord/callback`
* Press the `Save Changes` button.

# Laravel
> **Warning** <br>
> You must use this package in a fresh Laravel application otherwise unexpected behavior may occur.
## Install Larascord
```shell
composer require jakyeru/larascord
```
## Run the installation command
```shell
php artisan larascord:install
```
## Follow Larascord's instructions
* You can get your Discord application's `CLIENT ID` and `CLIENT SECRET` from the "OAuth2" tab of your application.
![](https://i.imgur.com/YJnM4H5.png)

Your application should now be able to authenticate users using Discord.