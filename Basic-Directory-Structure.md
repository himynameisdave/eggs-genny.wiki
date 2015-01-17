##Basic Directory Structure

The basic directory tree produced from running `yo eggs-genny` is as follows:

```
./
 | .bowerrc
 | app/
 | | css/
 | | | style.css
 | | | style.less
 | | img/
 | | | ...all image files go here...
 | | index.html
 | | js/
 | | | app.js
 | | lib
 | | | css/
 | | | | lesslie.less
 | | | | ...all other css lib files...
 | | | | js/
 | | | | ...all other js lib files...
 | | partials/
 | | | ...all partial files go here (Angular)...
 | bower.json
 | build/
 | | css/
 | | | styles.css
 | | index.html
 | | js/
 | | | scripts.js
 | | partials/
 | | | ...all partial files go here
 | gulpfile.js
 | node_modules/
 | | ...all node modules are installed into this directory...
 | package.json
```

Pretty ugly when it's guts are ripped right open for you, eh? Lets go through it together and make sense of what's going on.

---

####`.bowerrc`
This is the file that tells [Bower](http://bower.io) where it should install shit. This file sets it to `app/lib` so that they will go there while eggs-genny does it's thing.

####`app/`
This is the development folder for your app. All assets, styles, scripts and markups are in this folder.

#####`app/partials`
If you chose to install [Angular](https://github.com/himynameisdave/eggs-genny/wiki/AngularJS), you will get a folder called `partials` where you can stick your HTML partial files.

####`bower.json`
Like a `package.json` but for your Bower dependencies.

####`build/`
This is where the minified and production-ready version of your app is. By default this folder is empty until `gulp build` is run. Very minimal and once again if you use Angular your partials will also be here.

####*`tmp/`*
`tmp/` is a funny one because it is not listed, as it is only a temporary folder. It is used to store stuff during the ` gulp build` task and is deleted at the end of that build task.

####`gulpfile.js`
The goods. This is where all the sweet Gulp tasks are defined. You can read more on the build (coming soon).

####`node_modules`
Where npm modules are installed & stored.

####`package.json`
Defines all the dependencies for Gulp.