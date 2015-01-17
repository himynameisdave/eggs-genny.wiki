###Installation/Setup
It's pretty easy to install Yeoman and then eggs-genny, which are both available on the [npm](npmjs.com) registry. Dependencies are installed using [Bower](bower.io), and if you aren't familiar with that it's totally fine because eggs-genny takes care of all that for you. It uses [Gulp](http://gulpjs.com/) as a task runner (Grunt and pure-npm task-runners coming soon!), and even if you don't use it you should be able to follow the usage guides (coming soon) and understand what's going on.

####Step 1:
Install Yeoman. That `-g` means ~~gangster~~ global, as in it is globally available on your system.
```bash
npm install -g yo
```
As we said, you'll need Bower & Gulp, so if you want you can install as many as you want at the same time:
```bash
npm install -g yo bower gulp
```

Problems? [See below](https://github.com/himynameisdave/eggs-genny/wiki/Installation-Setup#what-the-s-h-i-t-is-this).

####Step 2:
Install the greatest Yeoman genny known to man:
```bash
npm install -g generator-eggs-genny
```
Thats it. You've got eggs-genny on your system.

####Step 3:
`[cd](http://en.wikipedia.org/wiki/Cd_%28command%29)` into your little rag-tag project and run:
```bash
yo eggs-genny
```

####Step 4a:
Answer some questions about the following dependencies:
- [jQuery](http://jquery.com/)
- [Angular](https://angularjs.org/)
- [Bootstrap](http://getbootstrap.com/) (only the CSS, [fuck their goofy JS components](http://getbootstrap.com/javascript/))
- [GSAP](http://greensock.com/gsap)

####Step 4b (for GSAP users):
Answer if you want [TweenLite & TimelineLite](https://greensock.com/docs/#/HTML5/GSAP/TweenLite/) or [TweenMax & TimelineMax](https://greensock.com/docs/#/HTML5/GSAP/TweenMax/), and then answer which GSAP plugins you want:
- [AttrPlugin](https://greensock.com/AttrPlugin)
- [CSSPlugin](https://greensock.com/CSSPlugin)
- [CSSRulePlugin](https://greensock.com/CSSRulePlugin)
- [EasePack](https://greensock.com/get-started-js#easing)
- [RaphaelPlugin](https://greensock.com/RaphaelPlugin)
- [RoundPropsPlugin](https://greensock.com/RoundPropsPlugin)
- [ScrollToPlugin](https://greensock.com/ScrollToPlugin)

####Step 5 (for some users):
eggs-genny attempts to do an `npm install` of the necessary dependencies. Depending on how permissions are configured on your system, you may also need to run it with `sudo` after doing step 4. You can see more about this [below](https://github.com/himynameisdave/eggs-genny/wiki/Installation-Setup#what-the-s-h-i-t-is-this).

---

###What the s-h-i-t is this?
![s-h-i-t](http://i.imgur.com/TrFjvAO.png)

Don't panic, it's all good. All you need to do is throw `sudo` in front of those commands and you should be good. Like this:

```bash
sudo npm install
```

`sudo` is short for [pseudoephedrine](http://en.wikipedia.org/wiki/Pseudoephedrine), which is what some commands need to be run on some people's system. 


