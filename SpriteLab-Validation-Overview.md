# Spritelab Validation Overview

The validation box in a level can look intimidating. There's like almost no clue what should go inside - what's up with that?

Maybe you start by experimenting and putting in a `console.log()` and see what happens?

_img_

Well, it just prints over and over again. That's because **code in the validation box runs every frame of the animation**. It's like extra code run every time.

But what if you wanted something to just happen once? Well, a nifty trick is to use the `World.frameCount` property, which keeps track of how many frames have occurred in a level. For example:

```javascript
if(World.frameCount == 1) {
  console.log("here!");
}
```

Will just print once! Hooray!

However, you might notice that the `Finish` button has disappeared from the level - you can't actually move on! That's because validation is expecting you to tell it when the level is over... which we haven't done. This is where we get some help from our engineer friends

**Summary:** _Img w/if statement and exactly-once vs all the time_

## Validation Functions

There are two sets of functions we can use for validation: [Validation Helper Functions]() and [Criterion Commands](). Let's start with validation helper functions:

_img w/setFail, setDelay, and check()_

- Explain setFail and why it's on the inside
- Explain setDelay and why it's on the inside
- explain check and why it's on the outside

_gif of failing validation bar_

To actually validate the level, we need to use the `addCriteria` function

_img with addCriteria and return true

- Explain structure of function
- Explain feedback strings

We can write our own code in these functions, including code from our helper libraries:

_img using getSprites() to check for number of sprites_

We can also use native Sprite Lab syntax here. For example, if there was something I knew how to do in Sprite Lab, I can code it there and press "Show Code" to see what the syntax is here

_gif showing how to get code to check costume_

And then use it in `addCriteria`

_code showing checking for a specific costume_

When you have multiple criteria, they're checked in the same order they're written. We can use this to our advantage to make more complex and specific feedback:

_example of evolving feedback, like: sprite, costume, sprite click event_

Writing validation code like this is just okay - ideally, we'd try and abstract these into functions that we can use to test criteria. That's what the criterion functions are for - to make it easier to write validation functions.

_show how to accomplish same as above with validation code_

The other advantage to criterion functions is they help keep track of events _over time_, which is tricky in our little validation window. Sure we can use `getEventLog()` to see any events that have happened throughout the level, but it's not so simple to pinpoint if an event has happened _this frame_. But luckily there are criterion functions for that.

_example of criterion function using previous_

In general, trying to detect changes between previous frames of an animation is tricky and something that validation functions or helper libraries need to help with.

**Summary:.** _img of new template for validation code with setDelay, setFail, addCriteria, and check()_

## Helper libraries

You can write your own helper libraries to help with validation, or use some that are already written. A popular one is `zCriterionValidationLibrary`, which adds more functions at your disposal. Once you add that library to your level, your standard validation template might look like this:

_validation template_

- Explain setupPrevious()
- Explain updateVars()
- Explain updatePrevious()

From there, you can use any of the functions defined in this library [link to documentation]()

If there's a function missing from there, you could probably add it - just check with whoever is maintaining these libraries for the right way to do that. As Sprite Lab grows, we'll likely need to keep updating these libraries.

**Summary**: _new template_
