##Development

#####*First, a quick word on Gulp:*

By default, eggs-genny uses [Gulp](http://gulpjs.com/) as a task-runner (porting it to Grunt soon, as well as a pure [npm-based](http://blog.keithcirkel.co.uk/why-we-should-stop-using-grunt/) solution!). Gulp was chosen because of it's simplicity as well as it's 'one-plugin/one-thing' mentality. Once you use Gulp and wrangle the concept of [task dependency](https://github.com/gulpjs/gulp/blob/master/docs/recipes/running-tasks-in-series.md) (i.e: Task B is dependent on Task A being done before it can start it's thing) it's super easy to get it to do whatever you want, synchronously or async. If you are a Grunt fan, help out the project by developing a Grunt build option (as I know more about Gulp than I do Grunt).

---

Even if you have no experience with a task runner, that's fine because I'm going to show you the exact commands you have to copy & paste into your terminal to start developing like a boss. Here's a rundown of the essential **development** tasks that eggs-genny offers (we'll cover tasks for building a production-ready app [over here](https://github.com/himynameisdave/eggs-genny/wiki/Gulp:-Build))

####Default
```
gulp
```

In Gulp, the `gulp` task is the default task. It sets up a development environment, by running some tasks outlined below:

#####`serve-me`

This sets up a `localhost` server. The port it listens to by default is `6969`, because I am inappropriate. So you can throw this url into your browser to see your app running right away:

```
http://localhost:6969/app/index.html
```

#####`reload-me`

Okay so if you aren't aware yet of the greatest developer tool ever invented, feast your eyes on [LiveReload](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei?hl=en) which is a free Chrome extension that, when configured, runs with Gulp. So you have the LiveReload going on that url above, and then whenever your files are changed, the page automagically reloads.

Here's what you do. You download the Chrome extension and run `gulp` or `gulp reload-me`, then in the browser window running your app turn on LiveReload. When Gulp spots changes to your main files under `app/`, such as your `css/style.less` file or your `js/script.js` file, or even your `.hmtl` files, it will trigger the LiveReload and the page is reloaded for you!

As mentioned, Gulp watches some files and runs tasks depending on what files are changed.
- all `.less` files are compiles to css on save
- any `.js` files changed get run through [js-hint](https://www.npmjs.com/package/gulp-jshint) and reported to the console
- and then as stated if any changes to main files are detected then the app will reload


#####`validate-me`

```
gulp validate-me
```

This one isn't part of the default `gulp` task or the `reload-me` task (though the `validate-js` task is used when .js files are saved). You can run this at any time to test your js and css at the same time. By the way, the command to just test the css is `validate-css`.

---

#####*Utilities*
Yeah, there's a few 'utility' functions. One is a hilarious error message and another just logs stuff in a more visible way. These will one day be npm modules too and will then just get required in so as to keep the `gulpfile.js` clean.

You can fully remove all instances of these if you want, they are non-essential.

#####*Supported browsers*

There is a variable at the top of the Gulpfile called `supportedBrowsers` which is how you can set which browsers [Autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer) will add vendor prefixes to support. By default it goes back to like the stone age:
```javascript
  supportedBrowsers = [ 'last 4 versions', '> 0.5%', 'ie 7', 'ff 3', 'Firefox ESR', 'Android 2.1' ];
```
...which of course you can reset to whatever you like. Read more on Autoprefixer and the various browser strings [over here](http://css-tricks.com/autoprefixer/).
