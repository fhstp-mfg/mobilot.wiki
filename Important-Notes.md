
## Permissions
**IMPORTANT**: You might need to manually change the owner of `app/storage`:

### macOS 
_Use `sudo` if necessary_

```php
chown -R $USER app/storage/
```


## Database config

Laravel requires to specify the `unix_socket` for some local environments such as MAMP:
```php
'unix_socket' => '/Applications/MAMP/tmp/mysql/mysql.sock'
```