
To get Mobilot running locally on your machine, do the following:


### Create database

Manually create a database named `mobilot` (MySQL).


### Install dependencies

- **Mac OS X**: `sh setup.sh` (_use `sudo` if necessary_)
- **Windows**: `setup.bat` (_run as administrator_)

This might take a while; the following steps are executed:

- Asks whether the database has already been created (Y/n), if yes:
- Asks what kind of environment you are using (H̲omestead/M̲AMP/X̲AMPP):
  - ...
- Executes `composer install`
- Creates `cache`, `logs`, `meta`, `sessions`, `views` directories in `app/storage/`
- Tries making current user the owner of `app/storage`
- Creates `public/upload` directory
- Executes `php artisan migrate`

**IMPORTANT**: You might need to manually change the owner of `app/storage` (_use `sudo` if necessary_):

**Mac OS X**:
```php
chown -R $USER app/storage/
```


### Config database

Copy `setup/database.php` to `app/config/` (for MAMP, XAMPP) or `app/config/local/` (for Homestead) and configure accordingly.

Laravel requires to specify the `unix_socket` for some local environments such as MAMP:
```php
'unix_socket' => '/Applications/MAMP/tmp/mysql/mysql.sock'