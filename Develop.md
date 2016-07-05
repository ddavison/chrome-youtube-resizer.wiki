## Develop the YouTube-Resizer extension

|Prereq's|Url|
|-----|---|
|Node.js Packaging manager (npm)|http://npmjs.org|

1. Check out the project from GitHub
2. `npm install` in the project directory
3. `bundle install` in the project directory
4. `grunt` to compile the source code

###Project Heirarchy:
```sh
project/
  src/  <-- all Sources, including images.  Everything in this folder will be transpiled or moved to distro
  dist/  <-- Distribution folder (what you can "Load Unpacked Extension" in Chrome). You will only see this folder after running `grunt`
  .travis.yml   <-- I might migrate this into travis later
  manifest.json  <-- The chrome manifest file.  This is core to Chrome Extensions
  package.json  <-- This file lets Grunt know which dependencies are required for the project
  Gruntfile.coffee  <-- build file.  This is what running `grunt` will read
  example.png  <-- just one example picture that is uploaded to the Chrome Web Store
```

###Load into Chrome to test

After running `grunt`, you'll see a directory created called `dist/`.  This folder is the extension directory.

1. In Chrome, type into the address bar: `chrome://extensions`
2. Check "Developer Mode" *(if it isn't already)*
3. Click "Load Unpacked Extension"
4. Navigate to the project directory, and click the `dist/` directory and Select it.