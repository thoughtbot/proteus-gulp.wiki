Follow these steps:

* Remove this line from your `package.json` (the version number may be different)...:
```
"gulp-ruby-haml": ...
```
* ... and add this one in its place (and update the version number [if there is a new one](https://www.npmjs.com/package/gulp-slim):
```
"gulp-slim": "~0.0.13",
```
* Run `npm install` from your terminal
* Swap out the `require('gulp-ruby-haml')` at the top of the `Gulpfile` with `gulp-slim` change `haml` to `slim` in the views and watch tasks. `gulp-slim` [has some options](https://www.npmjs.com/package/gulp-slim) you might like to use too.
* Change the file extensions in `/source/views` from `.haml` to `.slim` and convert your markup.

That's it!

By the way, the [Slim docs](http://slim-lang.com) are a great resource, and [HTML2Slim](https://html2slim.herokuapp.com) is a really handy way to convert templates easily.