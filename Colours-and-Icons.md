On the card, there is a colored bar with photos on it, and a few lines of text below it. The photos represent the users who made the change (up to 5). If there are more than five users, the last one will be replaced with a plus sign, and if no users are specified, it will show a placeholder image. Underneath the photo, is the name of the repository (the key in the `.json` file) and underneath that is the commit message. In the top right corner there is an icon showing the build status, and the status is also shown by the background color of the card. If the repository does not exist, or is not set up with Travis, it will not show.

### Icons
There are three possible icons, each one listed below
- Tick, representing the build passed
- Bug, representing the build failed

or
- Spanner, representing it is currently building

Screenshots are below

### Colours
Each state also has a colour
- Green, representing the build passed
- Red, representing the build failed

or
- Blue, representing it is currently building

Screenshots are below

***
### Screenshots
<kbd>
<img src="https://raw.githubusercontent.com/wiki/egkoppel/travis-radiator/images/green.png" width="800">
</kbd>

**Passed build**

No users specified
***
<kbd>
<img src="https://raw.githubusercontent.com/wiki/egkoppel/travis-radiator/images/red.png" width="800">
</kbd>

**Failed build**

Two users specified
***
<kbd>
<img src="https://raw.githubusercontent.com/wiki/egkoppel/travis-radiator/images/blue.png" width="800">
</kbd>

**Build in progress**

More than five users specified
