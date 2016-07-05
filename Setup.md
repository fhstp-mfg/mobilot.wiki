
To get Mobilot running locally on your machine, do the following:


### Create database

Manually create a database named `mobilot` (MySQL).


### Install dependencies

- **Mac OS X**: `sh setup.sh` (_use `sudo` if necessary_)
- **Windows**: `setup.bat` (_run as administrator_)

This setup will guide you through the process of installing Mobilot on your machine:

- Asks whether the database has already been created (Y/n), if yes:
- Attempts to create `cache`, `logs`, `meta`, `sessions`, `views` directories in `app/storage/`
- Attempts to create `public/upload` directory
- Executes `composer install`
- Asks what kind of environment you are using (H̲omestead/M̲AMP/X̲AMPP):
  - H̲omestead: Copies `setup/database.php` to `app/config/local/database.php`
  - M̲AMP/X̲AMPP: Copies `setup/database.php` to `app/config/database.php`
- **IMPORTANT**: Manually configure "app/config/database.php" before continuing. Press `ENTER when you are done.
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