# How to build and run Sengi
## Prerequisites 
### Node.js

You will need [Node.js](https://nodejs.org/en/) v10 installed, like 10.13.0 (due to Angular 7 incompatibilities, don't use v11 or higher).

We recommend using `nvm` to install and manage your node.js version, for Windows:

```
winget install --id "CoreyButler.NVMforWindows" --source winget
nvm install 10.13.0
nvm use 10.13.0
```

### Angular CLI

If you never installed Angular CLI, run:
```
npm install @angular/cli@7.3.0 --global
```

## Restore packages 
In the root folder, run:
```
npm install
```

## Build and run the project
Here are the most common commands:
### Run angular 
```
npm start
```

### Build angular for publication
```
npm run build
```
After the build process, you'll find a set of files (html, css, js, ...) in the `/dist` repository. You can copy all the content of it to any web server to serve Sengi.

### Run unit tests

```
npm test
```


