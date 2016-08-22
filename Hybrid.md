# Build
## iOS
In order to build the project for iOS, you have to run the following `python` script:
```sh
py cordova_prepare_ios.py
```
**Note**: Tested w/ `Python 2.7.9`

The script does the following:

1. Empties the `cordova/platforms/ios/www` folder
2. Copies necessary files from `public` to `cordova/platforms/ios/www` and ignores redundant files and folders
3. Copies everything from `cordova/platforms/ios/platform_www/plugins` to `cordova/platforms/ios/www/plugins`
4. Copies `cordova/platforms/ios/platform_www/cordova.js` to `cordova/platforms/ios/www`
5. Copies `cordova/platforms/ios/platform_www/cordova_plugins.js` to `cordova/platforms/ios/www`

**Note: This may change in the future !**

***


##ANDROID
In order to build the project for **Android**, the following `python` script has to be executed:
```sh
python cordova_prepare_android.py
```
**Note**: Tested w/ `Python 2.7.12`


The script copies all necessary files into `cordova/www` and not into the `platforms` folder. The files need to be located there as the default `index.html` and `.js` files are replaced with the content of this folder, upon building the platform.

After the script completed, the following steps must be made in order to build the final **.apk**:

> _NOTE: **Windows** used for building_

1. Navigate to the project folder of the whole project, in the command line. In this case `mobilot` and there to `cordova/plattforms/android`. 
2. In this folder execute the following command `cordova build --release android`. This will create an unsigned .apk file.