If your project doesn't need the Bourbon Suite, or if you want to swap them out for something else:

* Remove the following line from `package.json`:
```
"node-neat": ...
```
* Run "npm install" from your terminal
* Remove the following lines from your `Gulpfile.js`:
```
neat = require('node-neat').includePaths,
```
```
loadPath: [paths.scss].concat(neat)
```
* Remove these lines from `/source/assets/stylesheets/application.scss`:
```
@import "bourbon";
@import "neat";
@import "base/base";
```
* Delete the `/source/assets/stylesheets/base` directory to remove Bitters as well