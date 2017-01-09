Inside the `views` directory, add as many `.json` files, each one representing a view. The name of the view will be shown at the top of the radiator (it can have spaces).
Each line in the `.json` file should be in the format of
```json
   "Name":"URL"
```
where `Name` is the name to show on the screen, and `URL` is the repository name, e.g. `egkoppel/travis-radiator`.
Then on the computer that the radiator is running on go to _`url of radiator`_`/index.html, where `url of radiator` is the URL of your radiator, e.g. [`egkoppel.github.io/travis-radiator`](http://egkoppel.github.io/travis-radiator). Then type the name of your view without the `.json` extension, e.g. if you have a view file called `myview.json`, then you would put `myview` in the box, then click go.

For setting up photos see the [[photo configuration guide|photo configuration]].

For more information about the colouring scheme and icons, see the [[colouring and icons guide|Colours and Icons]].