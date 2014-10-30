Start a new project in your GitHub folder using the Phaser template from https://github.com/missionbit/phaser-template (click "Download ZIP").

Download the images we'll be using from here: http://bit.ly/mb-flappy-sprites (click "Download Gist"). Rename the "gist*" folder to "images" and put it in your new project's folder.

Everything from this point on we'll be doing in the `game.js` file.

To make sure all of the files are in the right place, change the `preload` method to use `'images/bird_1.png'` instead of `logo.png`. The line of code should look like this:

```javascript
        game.load.image('logo', 'images/bird_1.png');
```

Instead of the Mission Bit logo, you should now see a bird rotating around in the center of the screen.