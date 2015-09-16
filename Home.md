## Requirements
* Load Gulp build's NPM dependencies:

   ```
   sudo npm install --save-dev gulp gulp-util browserify vinyl-source-stream merge-stream del gulp-streamify gulp-rename gulp-sass gulp-if nconf gulp-jshint gulp-csslint require-dir
   ```
* Load express NPM dependencies

  ```
  sudo npm install --save-dev express method-override body-parser
  ```
* Create directory structure
* Create my typical .jshintrc, .csslintrc, and .bowerrc files.
* Create a minimal server.js file.
  * Have placeholders for the project name.
  * Make the build directory to a URL

    ```javascript
   app.use("/ngd3-client", express.static("./build"));
   ```
  * Include a test service as a sanity check:

    ```javascript
    app.get("/ngd3-services/test", function(req, res){
       res.send("OK")
    }); 
    ```
* Require the project name. 