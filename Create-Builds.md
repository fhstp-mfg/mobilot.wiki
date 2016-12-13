## Gulp tasks
Use the following Gulp tasks from `public/` to quickly bundle the app for production or during development and test files for correct annotation.

### `gulp` 
Create a single development-ready build.

### `gulp build` 
Create a single production-ready build.

### `gulp watch`
To actively watch changes during development. This executes `gulp build` on every change.

### `gulp test`
Run a simple test, whether your files are correctly annotated.

### `gulp clean`
Clean up the `bin/` directory.


## Platform Builds

### iOS
To build an iOS build run the following from the app directory:

```
sh build_ios.sh
```

Then, as usual, deploy the app to a connected device or the simulator with Xcode.