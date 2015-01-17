##Basic Directory Structure

The basic directory tree is as follows:

```
./
 | .bowerrc
 | app/
 | | css/
 | | | style.css
 | | | style.less
 | | img/
 | | ...all image files go here...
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