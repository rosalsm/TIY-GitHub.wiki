## Wiredep

Automatically wires up your Bower components to your HTML/(S)CSS based on dependencies (i.e. it automatically includes them in the correct order!)
It needs bower install.

To make it work:

1. `npm install --save-dev wiredep`

2. index.html  :css will be in the `<head>` and :js will be at the end of the `<body>`
```    
<!--bower:js or :css -->
<!--endbower -->
```
   name.scss //bower:scss

3. `npm run wiredep` (install wiredep local better than global)

4. after installing npm, bower and whatever you want to connect (ex font-awesome)
```
wiredep --verbose --src src/scss/main.scss
```


## Modernizr

Modernizr is a JavaScript library that detects which HTML5 and CSS3 features your visitor's browser supports. In detecting feature support, it allows developers to test for some of the new technologies and then provide fallbacks for browsers that do not support them.

## Normalize.css

Normalize.css is a small CSS file that provides better cross-browser consistency in the default styling of HTML elements. It's a modern, HTML5-ready, alternative to the traditional CSS reset.