To install the package, run:
```bash
composer require hydreflab/laravel-adr
```
Package requires Laravel >= 5.5. 

No additional service provider registration is required as package uses auto-discovery feature.

After, run:
```bash
php artisan vendor:publish --provider=HydrefLab\\Laravel\\ADR\\ADRServiceProvider
```
to create base action class in `app\Http\Actions` directory.
