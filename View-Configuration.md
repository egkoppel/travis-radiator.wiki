Inside the `views` directory, add as many `.json` files, each one representing a view. The name of the view will be shown at the top of the radiator (it can have spaces).
Each line in the `.json` file should be in the format of
```json
   "Name":"URL"
```
where `Name` is the name to show on the screen, and `URL` is the repository name, e.g. `egkoppel/travis-radiator`.
Then on the computer that the radiator is running on go to _`url of radiator`_`/index.html?name=`_`view`_, where `url of radiator` is the URL of your radiator, e.g. [`egkoppel.github.io/travis-radiator`](http://egkoppel.github.io/travis-radiator) and `view` is the name of the file representing that view, excluding the `.json` extension, e.g. if you have a view file called `myview.json`, then `view` would be replaced with `myview`.
You can have multiple view files, and each one would be shown by changing the `name` parameter in the URL.

For setting up photos see the [[photo configuration guide|photo configuration]].

For more information about the colouring scheme and icons, see the [[colouring and icons guide|Colours and Icons]].