##Bootstrap

[Bootstrap CSS](http://getbootstrap.com/css/) is one of the dependency options offered by eggs-genny. Note that this is just the CSS, not the JS. There are plans to bring in the Bootstrap JS stuff but not in the near future.

The JS components were left out because they were seen as not as crucial as the CSS. Also they are clunky, and when eggs-genny does support them, it will be in a modular sort of 'pick your modules' thing like they have.

---

###Whats Included

The Bootstrap CSS will live in `app/lib/css/` and be brought in before your stylesheet in the `index.html` file:

```html
<link rel="stylesheet" type="text/css" href="css/bootstrap.css"	/>
```

The unminified version is used in development but is minified during the build process.