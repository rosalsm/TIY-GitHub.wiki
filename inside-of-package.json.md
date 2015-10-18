 package.json has to be in the same level than index.html?? no, just follow the path

```
  "main": "src/index.html",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "browser-sync start --server --directory --files='src/*.html, src/main.css'",
    "sass": "node-sass src/scss/main.scss src/css/main.css",
    "install:bower": "bower install --save",
    "postinstall:bower": "wiredep --src 'src/*.html'",
    "postinstall": "bower install"
```


* `  "start": "browser-sync start --server --files='*.html,css/*.css,js/*.js'"`
* `  "sass":"node-sass src/scss/main.scss src/css/main.css --watch scss/"`