# Spritelab Validation Overview

![image](https://user-images.githubusercontent.com/68714964/200121872-e4ea7427-2ae2-44d4-863c-dfe06593613f.png)

The validation box in a level can look intimidating. There's like almost no clue what should go inside - what's up with that?

Maybe you start by experimenting and putting in a `console.log()` and see what happens?

![image](https://user-images.githubusercontent.com/68714964/200121931-afab1a32-9fed-4e51-a931-8f53a8cc5568.png)

Well, it just prints over and over again. 

![image](https://user-images.githubusercontent.com/68714964/200121967-f148fbfc-9eb0-4b2b-a438-b5c3717c37b4.png)

That's because **code in the validation box runs every frame of the animation**. It's like extra code that runs after your main Sprite Lab code has finished.

But what if you wanted something to just happen once? Well, a nifty trick is to use the `World.frameCount` property, which keeps track of how many frames have occurred in a level. For example:

![image](https://user-images.githubusercontent.com/68714964/200122041-6990912d-27d4-46c9-aa9c-733a9b2acdc0.png)

...results in it just being printed once:

![image](https://user-images.githubusercontent.com/68714964/200122080-f1c31a5b-58a1-4bc8-806f-51bca780dc66.png)

However, you might notice that the `Finish` button has disappeared from the level: 

![image](https://user-images.githubusercontent.com/68714964/200122096-a3bd93b5-a044-4798-8cd2-cfecf89faecf.png)

You can't actually move on! That's because validation expects you to tell it when the level is over... which we haven't done. This is where we get some help from our engineer friends in the next section...

**Summary:**
```javascript
if(World.frameCount == 1) {
  console.log("Anything in this if-statement will just happen once, on the first frame");
}a
console.log("Anything outside the if-statement will happen every frame of the animation, over and over again");
```

## Validation Functions

There are some functions hard-coded into Sprite Lab that we can use for validation: [Validation Commands](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/src/p5lab/spritelab/commands/validationCommands.js). Let's start with a few important new validation commands:

![image](https://user-images.githubusercontent.com/68714964/200122268-a8284acd-2d87-4fca-8e89-84f10128eace.png)

- `setFail` sets how long a level should wait before a feedback message appears. A purple bar will go across the bottom of the screen for the number of frames you tell it. **This should always be called just once, inside the if-statement**.
- `setDelay` sets how long a level should wait once a student successfully completes a level and show a green bar along the bottom. If the level was waiting for an event, the purple bar will reset and the green will appear instead. **This should always be called just once, inside the if-statement**.
- `check` is what starts our validation logic to check if the level is complete or not. **This should always be called on every frame of the animation, outside the if-statement**.

![validation-animation](https://user-images.githubusercontent.com/68714964/200123724-040dd0b3-df59-43cd-8451-77c2771aee12.gif)

To actually validate the level, we need to use the `addCriteria` function. **Always use this function inside the if-statment, so it runs just once**. 

For example, the animation above was created using this code:

![image](https://user-images.githubusercontent.com/68714964/200123809-b2e4eb60-783d-404c-b5e0-7290c9229e5a.png)

In general, this function looks like this:

```javascript
addCriteria(function() {
  // Add your logic here
  // return true to pass validation; return false if it hasn't passed yet
}, "validationString");
```

- The `function` gets called every frame of the level until it returns true. Once it returns true, it stops running.
  - The example above isn't actually working code because it doesn't return true or false. If I wanted to use this as a real example in a level, I could add `return true` to the end, which would make me pass the level no matter what.
- The `"validationString"` is a key for the feedback string that a student sees if they fail the validation. It should match one of the keys in this [`en_us.json`](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/i18n/spritelab/en_us.json) file.
  - There's a process for adding new feedback strings, but let's save that for another page in the wiki.

We can write our own code in these functions, including calling functions from the validation commands. For example, `getEventLog()` is a validation command I can use to check how many events have occurred over the course of the level.

We can also use native Sprite Lab syntax here. For example, if there was something I knew how to do in Sprite Lab, I can code it there and press "Show Code" to see what the syntax is here

![getCode](https://user-images.githubusercontent.com/68714964/200124542-d43d1d36-e9ad-4946-913b-4630ac929c81.gif)

And then use it in `addCriteria`

```javascript
addCriteria(function() {
  //Get all of the spriteIds in use. getSpriteIdsInUse returns an array of sprites in the order they're created.
  var sprites = getSpriteIdsInUse();
  //Check that we have at least one sprite and that it is the purple bunny
  return sprites.length >=1 && isCostumeEqual({id: sprites[0]}, "purple bunny");
}, "noPurpleBunny");
```

## A Tangent: Sprites and Events

When sprites are created on the screen, they're given a unique `id` in the order they're created. These ids are surprisingly simple: they're just a number. So the first sprite created on the screen has an `id` of 0:

![image](https://user-images.githubusercontent.com/68714964/200136888-3d7dfd19-3c62-4f4b-9d0c-096ec740ff8e.png)

When you click or touch a sprite, it creates an `event`. Events are also surprisingly simple - they're just strings formatted a specific way. Here's how click events look:

![clickEvents](https://user-images.githubusercontent.com/68714964/200137237-5ab79daf-2f52-461b-a01e-8decc27f9e3d.gif)

Generally, click events look like `whenClick: [spriteId]` or `whileClick: [spriteId]`.

Here's how touch events look:

![touchEvents](https://user-images.githubusercontent.com/68714964/200137297-a176bde3-4e6e-4fca-bbe7-1a101628438f.gif)

Generally, touch events look like `whenTouch: [movingSpriteId] [touchedSpriteId]` or `whileTouch: [movingSpriteId] [touchedSpriteId]`



There are two useful functions that get used pretty often: `getSpriteIdsInUse()` and `getEventLog()`




## Multiple Criteria & Using Functions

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
