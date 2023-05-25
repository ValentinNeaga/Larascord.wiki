# Publishing Configuration
You can publish Larascord's configuration using the following commands:
```shell
php artisan larascord:publish
```
```shell
php artisan vendor:publish --provider="Jakyeru\Larascord\LarascordServiceProvider" --tag="config"
```
#### You can also forcefully publish Larascord's configuration, overwriting any existing configuration:
```shell
php artisan larascord:publish --force
```
_You shouldn't need these commands as the configuration is automatically published when the package is installed._

# Publishing Migrations
You can publish Larascord's migrations using the following command:
```shell
php artisan vendor:publish --provider="Jakyeru\Larascord\LarascordServiceProvider" --tag="migrations"
```