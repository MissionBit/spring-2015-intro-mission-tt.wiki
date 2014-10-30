# Setup

Start a new project in your GitHub folder using the Phaser template from https://github.com/missionbit/phaser-template (click "Download ZIP").

Download the images we'll be using from here: http://bit.ly/mb-flappy-sprites (click "Download Gist"). Rename the "gist*" folder to "images" and put it in your new project's folder.

Everything from this point on we'll be doing in the `game.js` file.

To make sure all of the files are in the right place, change the `preload` method to use `'images/bird_1.png'` instead of `logo.png`. The line of code should look like this:

```javascript
        game.load.image('logo', 'images/bird_1.png');
```

Instead of the Mission Bit logo, you should now see a bird rotating around in the center of the screen.

Let's clean that up a bit and change everything that says `'logo'` to `'bird'`. You should see it twice, once in `preload` and once in `create`.

# Animation

A spritesheet is just a big image file where you have each frame of animation in a grid.

We can make the bird flap by using a [spritesheet](http://docs.phaser.io/Phaser.Loader.html#spritesheet) instead of a single image. Change your `game.load.image('bird', 'images/bird_1.png')` code to use the spritesheet like this:

```javascript
        game.load.spritesheet('bird', 'images/bird_sheet.png', 68, 48);
```

We haven't told it to do any animation yet, so it should look the same at this point. To add the animation, we just define an animation called `'flap'` to tell it which frames to play, at what speed, and in what order and then tell it to play the `'flap'` animation (this code should go after `this.sprite.anchor.setTo(0.5, 0.5)`):

```javascript
        this.sprite.animations.add('flap', [0,1,2,1], 10, true);
        this.sprite.animations.play('flap');
```

# Physics

Next we want to add physics to our sprite and add gravity in our `create` method after we've set up the sprite:

```javascript
        game.physics.enable(this.sprite);
        game.physics.arcade.gravity.y = 100;
```

To prevent it from falling off the screen for now, you can add this code:

```javascript
        // Stop the bird from falling off the screen, for now
        this.sprite.body.collideWorldBounds = true;
```