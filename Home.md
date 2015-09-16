## Requirements
* Load Gulp build's NPM dependencies:

   ```
   sudo npm install --save-dev gulp gulp-util browserify vinyl-source-stream merge-stream del gulp-streamify gulp-rename gulp-sass gulp-if nconf gulp-jshint gulp-csslint require-dir
   ```
* Load express NPM dependencies

  ```
  sudo npm install --save-dev express method-override body-parser
  ```
* Create a minimal server.js file.
  * Include a test service as a sanity check:

    ```javascript
    app.get("/ngd3-services/test", function(req, res){
       res.send("OK")
    }); 
    ```
