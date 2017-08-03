# Welcome to the dev-smart-contextual-assistance-app wiki!

## How to deploy it to run on github-pages
1. Execute `npm install` at `/rethink/`
2. Edit rethink/src/environments/environment.prod.ts to your domain on host option
3. Execute npm run build
4. Copy all data inside rethink/dist folder to gh-pages branch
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
   1. Edit  ``` <base href="/"> to <base href="/dev-smart-contextual-assistance-app/"> ```
  
   


