# Javascript (clicks)

HTML is about structure, CSS is about presentation, and Javascript is
about function. Javascript is the programming language of the web, and
we'll be spending a lot of time with it this semester.

Javascript is less forgiving than HTML. It doesn't try and work around
your mistakes. All of us are here to help you along here, so
feel free to ask for help if you see a warning or error you don't
understand or if things just aren't working. Brackets and Chrome will 
try and help you find these sorts of mistakes, but it takes some practice
to learn how to decipher what they're saying.

Most developers use a library to make writing browser code a little
easier, so we're going to skip right to that step. jQuery is the most
popular choice so we'll start with that one.

* http://bit.ly/mbit-intro-clicks
* http://jquery.com
* http://codecademy.com/tracks/javascript
* http://codecademy.com/tracks/jquery

Download the gist from mbit-intro-clicks and put it in
a `clicks` folder in your repository.


These comments in the javascript file tell Brackets to warn you when there are problems with your javascript.

```javascript
/*global $*/
/*jslint sloppy: true, browser: true*/
```

## Replace text on load

Now go back to your clicks.js file and add the following code:
```javascript
$("h1.page-title").text("My code runs!");
```

Now when you save it, you shouldn't get any warnings. These comments
tell Brackets that we are using jQuery, and that we don't want to
use a stricter subset of JavaScript just yet.

Now when you refresh the page it should say "My code runs!"
instead of "We'll replace this title".

## Move logo to click position

The next thing we want to try is to do something when we click the
page. We can do this by telling jQuery to call a function when
we click anywhere on the page. Add this code to the bottom of
your `clicks.js` file:

```javascript
$(window).on('click', function (e) {
    $('img.logo').css({left: e.pageX});
});
```

And to move vertically:

```javascript
$(window).on('click', function (e) {
    $('img.logo').css({left: e.pageX,
                       top: e.pageY});
});
```

## Add a transition

What are some other things we can do with this? One is to make it
smoothly transition from one position to the other. We can do this
by adding `transition: 1s` to the CSS rule for `img.logo`.

Here's some other things you can do:

## Rotate

```css
.rotated {
    -webkit-transform: rotate(360deg);
}
```

With this handler:

```javascript
$(window).on('click', function (e) {
    $('.logo').css({left: e.pageX,
                    top: e.pageY});
    $('.logo').toggleClass('rotated');
});
```

## Follow the mouse

Change the handler to use `'mousemove'` rather than click

## Flip

Change the CSS rule for `rotated` to:

```javascript
.rotated {
    -webkit-transform: rotateY(180deg);
}
```

## Vibrate

To make it vibrate, you periodically manipulate the
margins. Since transitions were turned on we can do this periodically.

```javascript
setInterval(function () {
    $('.logo').css({
        'margin-left': 200 * Math.random() - 100
    });
}, 200);
```

You can the random number generator to apply it to both axes

```javascript
function randomMargin() {
    return Math.random() * 200 - 100;
}
setInterval(function () {
    $('.logo').css({
        'margin-left': randomMargin(),
        'margin-right': randomMargin()
    });
}, 200);
```

## Bounce around the screen

```javascript
var vx = Math.random() * 10 - 5;
var x = $(window).width() / 2;

setInterval(function () {
    $('.logo').css({
        left: x
    });
    x = x + vx;
}, 20);
```

And vertical movement:

```javascript
var vx = Math.random() * 10 - 5;
var vy = Math.random() * 10 - 5;
var x = $(window).width() / 2;
var y = $(window).height() / 2;

setInterval(function () {
    $('.logo').css({
        left: x,
        top: y
    });
    x = x + vx;
    y = y + vy;
}, 20);
```

And finally we can add the conditions to make it bounce, first just in
the horizontal direction.

```javascript
var vx = Math.random() * 10 - 5;
var vy = Math.random() * 10 - 5;
var x = $(window).width() / 2;
var x = $(window).height() / 2;

setInterval(function () {
  $('.logo').css({
      left: x,
      top: y
  });
  x = x + vx;
  y = y + vy;
  if (x < 0) {
      x = 0;
      vx = -vx;
  } else if (x > $(window).width()) {
      x = $(window).width();
      vx = -vx;
  }
}, 20);
```

Then in both directions

```javascript
var vx = Math.random() * 10 - 5;
var vy = Math.random() * 10 - 5;
var x = $(window).width() / 2;
var y = $(window).height() / 2;

setInterval(function () {
  $('.logo').css({
      left: x,
      top: y
  });
  x = x + vx;
  y = y + vy;
  if (x < 0) {
      x = 0;
      vx = -vx;
  } else if (x > $(window).width()) {
      x = $(window).width();
      vx = -vx;
  }
  if (y < 0) {
      y = 0;
      vy = -vy;
  } else if (y > $(window).height()) {
      y = $(window).height();
      vy = -vy;
  }
}, 20);
```

## Move in a circle


```javascript
var x = $(window).width() / 2;
var y = $(window).height() / 2;
var theta = 0;
var vtheta = Math.PI / 180;
var r = 60;
setInterval(function () {
    $('.logo').css({
        'left': x + r * Math.cos(theta),
        'top': y + r * Math.sin(theta)
    });
    theta = theta + vtheta;
}, 20);
```

# More Resources
* http://css3.bradshawenterprises.com/transitions/
* https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Using_CSS_transitions