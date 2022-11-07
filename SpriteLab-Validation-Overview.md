# Spritelab Validation Overview

TLDR: jump to <a href="#readyForValidation">I'm Ready - Let's Write Validation Code</a>

- <a href="#gettingStarted">Getting Started</a>
- <a href="#validationFunctions">Validation Functions</a>
- <a href="#tangentSpritesEvents">A Tangent: Sprites and Events</a>
- <a href="#criterionCommands">Criterion Commands & Helper Libraries</a>
- <a href="#readyForValidation">I'm Ready - Let's Write Validation Code</a>

## <a name="gettingStarted">Getting Started</a>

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

## <a name="validationFunctions">Validation Functions</a>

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
You can add multiple `addCriteria` functions to a level to check for different things. If you do, they follow these rules:
- Each criteria is checked until it becomes true. Once it's true, it is no longer checked.
- At the end of the `failTime`, the criteria are examined in the same order you code them in the level and the top-most feedback string is displayed. This means you should write criteria to match the order of tasks you expect students to complete in a level (ie: "add a sprite, then add an event, then have the sprite say something when you click it").
- In the console, there is a helpful debugging message that displays the state of each criteria. 

![debugCriteria](https://user-images.githubusercontent.com/68714964/200138903-a4a1e9be-0b3f-46b1-9961-f841e2e2638a.gif)

In the animation above, I met 2 criteria but not the other 3. And since the top-most criteria wasn't met (visiting all the storytellers), that's the feedback string I receive. If I run the level again and visit all 3 storytellers but still have an error, then a lower feedback string will be displayed.

**Summary:**
```javascript
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);

  //first criteria
  function addCriteria(function() {
    //Add your validation code and return true or false
    //To make this easier to templatize: right now this just returns true
    return true;
  }, "validationString");

  //second criteria
  function addCriteria(function() {
    //Add your validation code and return true or false
    //To make this easier to templatize: right now this just returns true
    return true;
  }, "validationString");

  //etc etc

}

check();
```

## <a name="tangentSpritesEvents">A Tangent: Sprites and Events</a>

When sprites are created on the screen, they're given a unique `id` in the order they're created. These ids are surprisingly simple: they're just a number. So the first sprite created on the screen has an `id` of 0:

![image](https://user-images.githubusercontent.com/68714964/200136888-3d7dfd19-3c62-4f4b-9d0c-096ec740ff8e.png)

When you click or touch a sprite, it creates an `event`. Events are also surprisingly simple - they're just strings formatted a specific way. Here's how click events look:

![clickEvents](https://user-images.githubusercontent.com/68714964/200137237-5ab79daf-2f52-461b-a01e-8decc27f9e3d.gif)

Generally, click events look like `whenClick: [spriteId]` or `whileClick: [spriteId]`.

Here's how touch events look:

![touchEvents](https://user-images.githubusercontent.com/68714964/200137297-a176bde3-4e6e-4fca-bbe7-1a101628438f.gif)

Generally, touch events look like `whenTouch: [movingSpriteId] [touchedSpriteId]` or `whileTouch: [movingSpriteId] [touchedSpriteId]`

There are two useful functions that get used pretty often: `getSpriteIdsInUse()` and `getEventLog()`. Using these two together, you can start to validate click and touch events
- `getSpriteIdsInUse()` returns a list of spriteIds in the order they were created. Most of the time, the list looks like [0, 1, 2...] for however many sprites someone added to the screen
- `getEventLog` returns an array where each element is a string in a format like the ones above.

Some of the commands within Sprite Lab itself don't use spriteIds, but instead use what I'll call _selectors_:
- `{id: 0}`
- `{costume: "purple bunny"}`
- `{name: "mySprite"}`

For example, with the purple bunnies in the animations above, this will set the x-location of the upper-left bunny:
```javascript
setProp({id: 1}, "x", 0);
```

But this will set the x-location of _all_ the bunnies:
```javascript
setProp({costume: "purple bunny"}, "x", 0);
```
Using everything in this section together, we could do something like check if a bunny sprite touched a corgi sprite:

```javascript
addCriteria(function()
  var events = getEventLog();
  //check that we had an event
  if(events.length == 0) {
    return false;
  }
  var mostRecentEvent = events[events.length - 1];
  //check that it was a touch event
  if(mostRecentEvent.includes("Touch") == false) {
    return false;
  }
  //This means mostRecentEvent is a string with the format "whenTouch: # #"
  //So let's split the string by the spaces to isolate the last two spriteIds
  var eventComponents = mostRecentEvent.split(" ");
  var movingSpriteId = eventComponents[1];
  var touchedSpriteId = eventComponents[2];
  //Let's check if they're the costumes we wanted using the isCostumeEqual function from Sprite Lab
  if(isCostumeEqual({id: movingSpriteId}, "purple bunny") && isCostumeEqual({id: touchingSpriteId}, "corgi")) {
    return true;
  } else {
    return false;
  }
), "noTouchingSprites");
```
### Holy crap that's a lot of code just to check one thing!

### Don't actually write validation code like this! This is an example just to prove a point!

Let's start talking about helper libraries and criterion functions that can help simplify all of this.

**Summary:**
- spriteIds are just numbers in the order they're created. You can use `getSpriteIdsInUse()` to get a list of current sprite Ids.
- events are just strings formatted a certain way. You can use `getEventLog()` to get a list of all the events that have occurred while a level has been running
  - Click events look like `whenClick: [spriteId]`
  - Touch events look like `whenTouch: [movingSpriteId] [touchedSpriteId]`
- Some native Sprite Lab functions use selectors, like `{costume: 'purple bunny'}`, which affects all sprites with that property.
- All of this makes from-scratch validation code long and complex - **use criterion commands and libraries instead** (see below)

## <a name="criterionCommands">Criterion Commands & Helper Libraries</a>

The ideal validation for a level has as many `addCriteria` functions as it needs, but each criteria function is at most 3 lines and typically relies on calls to external functions:

```javascript
//Level instructions: create a sprite and add a click event so that when the sprite is clicked, it says something
if (World.frameCount == 1) {
  //check that there's at least 1 sprite
  addCriteria(function() {
    return minimumSprites(1);
  }, "noSprites");
  //check that the student clicked the sprite while the level was running
  addCriteria(function() {
    return anySpriteClicked();
  }, "clickAnySprite");
  //check that, after they clicked the sprite, an event happened (ie: there's a `when sprite clicked` block in their code)
  addCriteria(function(){
    return clickEventFound();
  }, "clickButNoEvent");
  //check that, after they clicked the sprite, a sprite starting speaking
  addCriteria(function(){
    return clickEventFound() && anySpriteSpeaks();
  }, "clickButNoSay");
}

check();
```
This is only possible with the use of **criterion commands** and **helper libraries**.

**Criterion commands** are defined by engineers and are available by default in any Sprite Lab level. [You can view the criterion commands here](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/src/p5lab/spritelab/commands/criterionCommands.js). All of the functions in the above example are criterion commands and can be used in any sprite lab level.

**Helper libraries** can be added to a level on a case-by-base basis within the levelbuilder editor. They have a convention of starting with `z` so that they are loaded _after_ all of the other libraries are loaded (this is kind of a hack to make this happen).

**When selecting a library, always use Ctrl+click** to make sure you don't [accidentally de-select the other libraries in the level](https://codedotorg.slack.com/archives/C03DBDN67B7/p1667510982636249).

![image](https://user-images.githubusercontent.com/68714964/200139299-1b1677ad-2e55-4466-8daa-1cca732f7099.png)

Helper libraries load **once** at the beginning of your code. Here are a few common helper validation libraries:

- [zCriterionValidationLibrary](https://github.com/code-dot-org/code-dot-org/wiki/zCriterionValidationLibrary-Documentation): a library created by Dan while working with the new criterion forms of validation. If you're not sure where to start with validation, this is a good library to load
- [zValidationHelperFunctions](https://github.com/code-dot-org/code-dot-org/wiki/zValidationHelperFunctions-Documentation): a library created by Mike when validating CSF Course F and Hello World levels. Not actively maintained, but may have a function or two not available anywhere else.

If you use the [zCriterionValidationLibrary](https://github.com/code-dot-org/code-dot-org/wiki/zCriterionValidationLibrary-Documentation) library, there are a few additional functions to add to your validation template:

```javascript
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious(); // <--- only when using zCriterionValidationLibrary helper library

  // addCriteria functions here

}
getHelperVars(); // <--- only when using zCriterionValidationLibrary helper library
check();
updatePrevious(); // <--- only when using zCriterionValidationLibrary helper library
```
These extra functions are required to use other functions in the library. A quick summary is:
- `setupPrevious()` sets up your validation code to also keep track of the state of the animation during the previous frame. This allows you to check when new events happen, or if an action happened at the same time as an event (like a sprite says something when clicked)
  - This is surprisingly tricky to keep track of without a helper library, and also super necessary for most post-Hello World sprite lab levels that use events.
- `getHelperVars()` gets the state of the level in the current frame (ie: current sprites, current event log, current background, etc) so they can be used in the `addCriteria` functions
- `updatePrevious()` saves the state of the level to a `previous` object (which we already setup). This lets us check when new events occur.
  - For example: comparing `getEventLog()` to `previous.eventLog` lets us know if a new event happened this frame

You can also create your own helper libraries to help with validation, which could be useful for special blocks use in certain levels. For example, `storylab` blocks have their own validation library that have additional functions for the `setHeading` and `setSubheading` blocks.

![image](https://user-images.githubusercontent.com/68714964/200150163-4d24a25d-8bd1-4e1d-aa6d-771b56e5f5f1.png)

**Summary:**
- Use [criterion commands](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/src/p5lab/spritelab/commands/criterionCommands.js) to simplify `addCriteria` functions
- Use helper libraries to simplify `addCriteria` functions. When in doubt, use the [zCriterionValidationLibrary](https://github.com/code-dot-org/code-dot-org/wiki/zCriterionValidationLibrary-Documentation)
  - If you do, use the template in the documentation page for each level
- You can create your own helper library to help with validation

## <a name="readyForValidation">I'm Ready - Let's Write Validation Code</a>

1) Add the [zCriterionValidationLibrary](https://github.com/code-dot-org/code-dot-org/wiki/zCriterionValidationLibrary-Documentation) helper library to your level. **Use Ctrl+click** to add it to the box!

![image](https://user-images.githubusercontent.com/68714964/200139299-1b1677ad-2e55-4466-8daa-1cca732f7099.png)

2) Copy-and-paste this template into the level:
```javascript
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious(); 

  addCriteria(function() {
    //update to the criteria you want
    return true;
  }, "");

}
getHelperVars();
// drawHandsOnUnclickedSprites() //uncomment on levels where the user needs to click sprites to advance
check();
updatePrevious();
```
3) Read the [zCriterionValidationLibrary Documentation](https://github.com/code-dot-org/code-dot-org/wiki/zCriterionValidationLibrary-Documentation) and the [criterion commands](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/src/p5lab/spritelab/commands/criterionCommands.js) to determine what types of functions you can use for validation. Many functions include links to existing levels you can reference.

4) Add your `addCriteria()` functions for each thing you want to test

5) Either use an existing [feedback string](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/i18n/spritelab/en_us.json), or create a new tab at the bottom of [this Validation Strings Google Sheet](https://docs.google.com/spreadsheets/d/1qnCtzg5lxfyFt7-vuUy_UYMhs-f96wxM6A-Vxj3L8n4/edit#gid=0) and add the feedback string there. See the `cscLandmark` and `cscBookcover` tabs as examples. (This part could use a more formal process, but for now: this is what we've got!)