###Installation/Setup
It's pretty easy to install Yeoman and then eggs-genny, which are both available on the [npm](npmjs.com) registry. Dependencies are installed using [Bower](bower.io), and if you aren't familiar with that it's totally fine because eggs-genny takes care of all that for you. Just make sure you [install it](http://bower.io/#install-bower) real quick.

####Step 1:
Install Yeoman.
```bash
npm install -g yo
```
You should have [Bower](http://bower.io/) and [Grunt](http://gruntjs.com/), and if you don't then run this:
```bash
npm install --global yo bower grunt-cli
```
####Step 2:
Install the greatest Yeoman genny known to man (step off, [generator-angular](https://github.com/yeoman/generator-angular)!):
```bash
npm install -g generator-eggs-genny
```

####Step 3:
`cd` into your little rag-tag project and run:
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
eggs-genny attempts to do an `npm install` of the necessary dependencies. Depending on how permissions are configured on your system, you may also need to run it with `sudo` after doing step 4:
```bash
sudo npm install
```