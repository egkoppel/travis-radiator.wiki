Inside the `views` directory, add as many `.json` files, each one representing a view.
The `json` file should be in the format of
```json
{
   "Name":"URL",
   "Second Name":"Second URL",
   "More names":"and URLs"
}
```
where `Name` is the name to show on the screen, and `URL` is the repository name, e.g. `egkoppel/travis-radiator`.
Then on the computer go to `url of radiator/index.html?name=name`, where `url of radiator` is the URL of your radiator, e.g. [`egkoppel.github.io/travis-radiator`](http://egkoppel.github.io/travis-radiator) and `name` is the name of your view, excluding the `.json` extension, e.g. if you have a view file called `myview.json`, then `name` would be `myview`.
Since the bars do not shrink, there is a maximum to the number of repositories in a single view. This will depend on your screen.