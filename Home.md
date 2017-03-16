# Welcome to the dev-smart-contextual-assistance-app wiki!

## How to deploy it to run on github-pages
1. Execute `npm install` at `/rethink/`
2. Copy `/rethink/node_modules` to `/`
3. Edit `node_modules` name folder (must be different [than](https://github.com/isaacs/github/issues/844) `node_modules` and `vendors`)
4. Copy `/rethink/src/` files and folders to `/`. At this moment you must have an index.html file at root of repository.
5. Create a new file with name `404.html` with this content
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
  </html>
```

6. Some changes on index.html file
   1. Edit <base href="/"> to <base href="/dev-smart-contextual-assistance-app/">
   2. Edit every src with "node_modules" to "folder_name", that you chose on step 2
   3. Add this script
```html
        <script>
          (function(){
            var redirect = sessionStorage.redirect;
            delete sessionStorage.redirect;
            if (redirect && redirect != location.href) {
              history.replaceState(null, null, redirect);
            }
          })();
        </script>
```
7. On systemjs.config.js file
   1. Add at packages `'.': { defaultJSExtensions: 'js' },`
   2. Edit npm folder_name at paths, that you chose at step 2
   3. Add at paths `"*": "*.js" `. Should be like this
```html 
    paths: {
         'npm:': 'folder/',
         "*": "*.js" 
       },
```
   


