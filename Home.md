# Welcome to the dev-smart-contextual-assistance-app wiki!

## How to deploy it to run on github-pages
1. Execute `npm install` at `/rethink/`
2. Copy `/rethink/node_modules` to `/`
3. Edit `node_modules` name folder (must be different [than](https://github.com/isaacs/github/issues/844) `node_modules` and `vendors`)
4. Copy `/rethink/src/` files and folders to `/` At this moment you must have an index.html file at root of repository
5. Create a new file with name `404.html` and this content
```html
  <!doctype html>
  <html>
    <head>
      <!-- This stores the URL the user was attempting to go to in sessionStorage,
      and then redirects all 404 responses to the app’s index.html page -->
      <script>
        sessionStorage.redirect = location.href;
      </script>
      <meta http-equiv="refresh" content="0;URL='http://rethink-project.github.io/dev-smart-contextual-assistance-app/'"></meta>
    </head>
    <body>
    </body>
  </html>```

