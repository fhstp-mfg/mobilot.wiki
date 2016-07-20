# Build
## iOS build
In order to build the project for iOS, you have to run the following `python` script in your Terminal:
```sh
py cordova_prepare_ios.py
```

The script does the following:

1. Empties the `cordova/platforms/ios/www` folder
2. Copies necessary files from `public` to `cordova/platforms/ios/www` and ignores redundant files and folders
3. Copies everything from `cordova/platforms/ios/platform_www/plugins` to `cordova/platforms/ios/www/plugins`
4. Copies `cordova/platforms/ios/platform_www/cordova.js` to `cordova/platforms/ios/www`
5. Copies `cordova/platforms/ios/platform_www/cordova_plugins.js` to `cordova/platforms/ios/www`

**NOTE: This may change in the future !**