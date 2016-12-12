
## Node and NPM
**macOS** We recommend using `nvm` for managing your `node` versions.

The following guide might help: 
http://mfg.fhstp.ac.at/development/webdevelopment/nvm/

## Bower
https://bower.io/

Mobilot is using Angular and many useful dependencies, which are mainly installed as bower modules.

We recommend you install `bower` as a global node module.

```
npm install bower -g
```

## Gulp CLI
[Gulp CLI "Getting Started" guide](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md)

> If you have previously installed a version of gulp globally, please run `npm rm --global gulp` to make sure your old version doesn't collide with `gulp-cli`.

We recommend instaling `gulp-cli` as a global node module.
```
npm install gulp-cli -g
```

## Composer
https://getcomposer.org/

Mobilot uses Composer for installing required server dependencies. To install Composer on your machine, follow guide of the official site:

https://getcomposer.org/doc/00-intro.md

**NOTE**: We recommend installing `composer` globally.

## Server Requirements

Check the minimal requirements for **Laravel 4.2** on the [official site](https://laravel.com/docs/4.2#server-requirements):
* PHP >= 5.4
* MCrypt PHP Extension

You will also require Python for some building scripts.
* Python 2.7 – https://www.python.org/downloads/
