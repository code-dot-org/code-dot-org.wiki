# zCriterionValidationLibrary Functions

To use these functions, **make sure to include the [zCriterionValidationLibrary](https://levelbuilder-studio.code.org/libraries/zCriterionValidationLibrary/) helper library with your level!**

When looking at a function: if there's a **See:** link, then it will take you to a level that uses that function for validation.

- <a href="#validationTemplate">Validation Template</a>
- <a href="#helperFunctions">Helper Functions</a>
- <a href="#spriteValidation">Sprite Validation</a>
- <a href="#eventValidation">Event Validation</a>
- <a href="#promptPrintValidation">Prompt & Print Validation</a>
- <a href="#worldValidation">World Validation</a>

# <a name="validationTemplate">Validation Template</a>

Copy-and-paste as the starting validation code for each level that will use this library.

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
// drawHandsOnUnclickedSprites(); //uncomment on levels where the user needs to click sprites to advance
check();
updatePrevious();
```
# <a name="helperFunctions">Helper Functions</a>
## Functions

<dl>
<dt><a href="#member">member(elt, array)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if an element is a member of an array. Equivalent to array.includes(elt).</p>
</dd>
<dt><a href="#getHelperVars">getHelperVars()</a></dt>
<dd><p>Updates several helper variables that are used in validation code:</p>
<ul>
<li>spriteIds - an array of all the current sprite IDs</li>
<li>animations - an array all the the animation costumes in use</li>
<li>eventLog - an array of all events during the course of a level, where each element is a string representing an onscreen event</li>
<li>printLog - an array of all printed text during the course of a level, where each element is a string that is created using print blocks</li>
<li>soundLog - an array of all sounds played during the running of a level</li>
<li>eventSpriteIds - an array of just the spriteIds who were involved in an event during the current frame of the level</li>
<li>promptVars - an object of all prompts that students have answered during the running of a level, in the form of {promptVariable: &quot;response&quot;}</li>
<li>spriteBehaviorsObj - an object of all current behaviors for any sprite on the screen
This function should get called in the validation code for every validation level (see example);</li>
</ul>
</dd>
<dt><a href="#setupPrevious">setupPrevious()</a></dt>
<dd><p>Sets up a <code>previous</code> object that&#39;s a snapshot of the state of the level from the previous frame. This is necessary to detect things like:</p>
<ul>
<li>Did a new event happen?</li>
<li>Did a sprite start speaking as a result of touching another sprite?</li>
<li>Did the background change when something happened?
This function should get called in the validation code for every validation level (see example);</li>
</ul>
</dd>
<dt><a href="#updatePrevious">updatePrevious()</a></dt>
<dd><p>Updates the previous object at the very end of the validation code. This function should get called in the validation code for every validation level (see example);</p>
</dd>
<dt><a href="#extendFailTime">extendFailTime(n)</a> ⇒ <code>boolean</code></dt>
<dd><p>Extends the fail time in a level, such as when the user interacts with a sprite.</p>
</dd>
</dl>

<a name="member"></a>

## member(elt, array) ⇒ <code>boolean</code>
Checks if an element is a member of an array. Equivalent to array.includes(elt).

**Kind**: global function  
**Returns**: <code>boolean</code> - true if member, false otherwise  

| Param | Type | Description |
| --- | --- | --- |
| elt |  | the element to check for |
| array | <code>array</code> | the array to search through for the element |

**Example**  
```js
var colors = ["red", "green", "blue"];
// This will return true
member("red", colors);
// This will return false
member("orange", colors);
```
<a name="getHelperVars"></a>

## getHelperVars()
Updates several helper variables that are used in validation code:
- spriteIds - an array of all the current sprite IDs
- animations - an array all the the animation costumes in use
- eventLog - an array of all events during the course of a level, where each element is a string representing an onscreen event
- printLog - an array of all printed text during the course of a level, where each element is a string that is created using print blocks
- soundLog - an array of all sounds played during the running of a level
- eventSpriteIds - an array of just the spriteIds who were involved in an event during the current frame of the level
- promptVars - an object of all prompts that students have answered during the running of a level, in the form of {promptVariable: "response"}
- spriteBehaviorsObj - an object of all current behaviors for any sprite on the screen
This function should get called in the validation code for every validation level (see example);

**Kind**: global function  
**Summary**: Updates several helper variables that are used in validation code  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();

  // addCriteria functions here

}
getHelperVars(); //<-----------
check();
updatePrevious();
```
<a name="setupPrevious"></a>

## setupPrevious()
Sets up a `previous` object that's a snapshot of the state of the level from the previous frame. This is necessary to detect things like:
- Did a new event happen?
- Did a sprite start speaking as a result of touching another sprite?
- Did the background change when something happened?
This function should get called in the validation code for every validation level (see example);

**Kind**: global function  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious(); //<-----------

  // addCriteria functions here

}
getHelperVars();
check();
updatePrevious();
```
<a name="updatePrevious"></a>

## updatePrevious()
Updates the previous object at the very end of the validation code. This function should get called in the validation code for every validation level (see example);

**Kind**: global function  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();

  // addCriteria functions here

}
getHelperVars();
check();
updatePrevious(); // <-----------
```
<a name="extendFailTime"></a>

## extendFailTime(n) ⇒ <code>boolean</code>
Extends the fail time in a level, such as when the user interacts with a sprite.

**Kind**: global function  
**Returns**: <code>boolean</code> - always returns true so it can be used within the `return` part of criterion commands.  
**See**

- [Click here for example - extending after answering prompt](https://levelbuilder-studio.code.org/levels/41449/)
- [Click here for example - extending whenever a click event happens regardless of validation](https://levelbuilder-studio.code.org/levels/41451/)


| Param | Type | Description |
| --- | --- | --- |
| n | <code>number</code> | the amount of frames to extend the fail time by. |

**Example**  
```js
//Extends the fail time by 45 frames (1.5 seconds)
addCriteria(function() {
   return checkAtLeastNPromptsAnswered(1) && extendFailTime(45);
 }, "cscFunctionsPromptNotAnswered");
```
 # <a name="spriteValidation">Sprite Validation</a>
## Functions

<dl>
<dt><a href="#checkMovedSpritePin">checkMovedSpritePin(spriteId)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a particular sprite was moved from the default (200, 200) location in a level</p>
</dd>
<dt><a href="#checkNotDefaultSize">checkNotDefaultSize(spriteId)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if the sprite&#39;s size has been changed from the default. <em>Not</em> designed to be used in an event.</p>
</dd>
<dt><a href="#checkNotDefaultCostume">checkNotDefaultCostume(spriteId, defaultCostume)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if the sprite&#39;s costume has been changed from the default. <em>Not</em> designed to be used in an event.</p>
</dd>
<dt><a href="#checkSpriteSpeech">checkSpriteSpeech(spriteId)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a particular sprite was speaking when the program started running. <em>Not</em> designed to be used in an event.</p>
</dd>
<dt><a href="#atLeastOneFromCostumes">atLeastOneFromCostumes(spriteCostumes)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if at least one of the costumes (in an array) is set to a sprite in the scene</p>
</dd>
<dt><a href="#exactlyOneFromCostumes">exactlyOneFromCostumes(spriteCostumes)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if there is exactly one of the costumes from the array of costumes (ie: the level expects just one character, but a student added many)</p>
</dd>
<dt><a href="#getExactlyOneSpriteIdFromCostumes">getExactlyOneSpriteIdFromCostumes(spriteCostumes)</a> ⇒ <code>number</code></dt>
<dd><p>Returns the spriteId of a sprite that has the costume in the array. Should be used with exactlyOneFromCostumes() to ensure there is a unique ID returned. If there is no sprite: -1 is returned</p>
</dd>
</dl>

<a name="checkMovedSpritePin"></a>

## checkMovedSpritePin(spriteId) ⇒ <code>boolean</code>
Checks if a particular sprite was moved from the default (200, 200) location in a level

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the specific sprite was moved before the level started, and false otherwise  
**See**: [Click here for example - Check if we move the sprite](https://levelbuilder-studio.code.org/levels/41259/)  

| Param | Description |
| --- | --- |
| spriteId | the sprite to check if it was touched, usually accessed via spriteIds[] array |

**Example**  
```js
addCriteria(function() {
   return spriteIds.length >= 1 && checkMovedSpritePin(spriteIds[0]);
 }, "changeLocation");  // include i18n feedback string
```
<a name="checkNotDefaultSize"></a>

## checkNotDefaultSize(spriteId) ⇒ <code>boolean</code>
Checks if the sprite's size has been changed from the default. *Not* designed to be used in an event.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the specific sprite is not still the default size, and false otherwise  
**See**: [Click here for example - Check if we resized a sprite](https://levelbuilder-studio.code.org/levels/41221/)  

| Param | Description |
| --- | --- |
| spriteId | the sprite to check the size, usually accessed via spriteIds[] array |

**Example**  
```js
addCriteria(function() {
    return checkNotDefaultSize(spriteIds[0]);
  }, "useSetpropBlock");
```
<a name="checkNotDefaultCostume"></a>

## checkNotDefaultCostume(spriteId, defaultCostume) ⇒ <code>boolean</code>
Checks if the sprite's costume has been changed from the default. *Not* designed to be used in an event.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the specific sprite is not the default costume, and false otherwise  
**See**: [Click here for example - Add a landmark](https://levelbuilder-studio.code.org/levels/41276/)  

| Param | Type | Description |
| --- | --- | --- |
| spriteId |  | the sprite to check the costume, usually accessed via spriteIds[] array |
| defaultCostume | <code>string</code> | the default costume in the level. This can be accessed by dragging out a sprite block, then viewing the code and looking at the costume that is generated |

**Example**  
```js
//Checks whether the second sprite is not the default costume
 addCriteria(function() {
   return spriteIds.length >= 2 && checkNotDefaultCostume(spriteIds[1], "red_shirt_wave2");
 }, "cscLandmarkChangeCostume");  // include i18n feedback string
```
<a name="checkSpriteSpeech"></a>

## checkSpriteSpeech(spriteId) ⇒ <code>boolean</code>
Checks if a particular sprite was speaking when the program started running. _Not_ designed to be used in an event.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the specific sprite is speaking when the program is run, and false otherwise  
**See**: [Click here for example - Make your characters say something](https://levelbuilder-studio.code.org/levels/41231/)  

| Param | Description |
| --- | --- |
| spriteId | the sprite to check if it is speaking, usually accessed via spriteIds[] array |

**Example**  
```js
addCriteria(function() {
    return checkSpriteSpeech(spriteIds[0]);
  }, "noSpeech");
```
<a name="atLeastOneFromCostumes"></a>

## atLeastOneFromCostumes(spriteCostumes) ⇒ <code>boolean</code>
Checks if at least one of the costumes (in an array) is set to a sprite in the scene

**Kind**: global function  
**Returns**: <code>boolean</code> - true if at least one of these costumes is in the scene, false otherwise  
**See**: [Click here for example - checking for an octopus](https://levelbuilder-studio.code.org/levels/47067/)  

| Param | Description |
| --- | --- |
| spriteCostumes | An array of costumes (as strings) to check for |

**Example**  
```js
addCriteria(function() {
    return World.frameCount == 1 && atLeastOneFromCostumes(["octopus_green", "octopus_purple", "octopus_red"]);
  }, "There is no octopus at the beginning of the scene!");
```
<a name="exactlyOneFromCostumes"></a>

## exactlyOneFromCostumes(spriteCostumes) ⇒ <code>boolean</code>
Checks if there is exactly one of the costumes from the array of costumes (ie: the level expects just one character, but a student added many)

**Kind**: global function  
**Returns**: <code>boolean</code> - true if exactly one of these costumes is in the scene, false otherwise  
**See**: [Click here for example - checking for an octopus](https://levelbuilder-studio.code.org/levels/47067/)  

| Param | Description |
| --- | --- |
| spriteCostumes | An array of costumes (as strings) to check for |

**Example**  
```js
addCriteria(function() {
    return World.frameCount == 1 && exactlyOneFromCostumes(["octopus_green", "octopus_purple", "octopus_red"]);
  }, "There are too many octopi in the beginning of this scene!");
```
<a name="getExactlyOneSpriteIdFromCostumes"></a>

## getExactlyOneSpriteIdFromCostumes(spriteCostumes) ⇒ <code>number</code>
Returns the spriteId of a sprite that has the costume in the array. Should be used with exactlyOneFromCostumes() to ensure there is a unique ID returned. If there is no sprite: -1 is returned

**Kind**: global function  
**Returns**: <code>number</code> - number representing the spriteId; -1 otherwise  
**See**: [Click here for example - checking for an octopus](https://levelbuilder-studio.code.org/levels/47067/)  

| Param | Description |
| --- | --- |
| spriteCostumes | An array of costumes (as strings) to check for |

**Example**  
```js
addCriteria(function() {
    var octopusId = getExactlyOneSpriteIdFromCostumes(["octopus_green", "octopus_purple", "octopus_red"]);
    return checkSpriteTouchedThisFrame() && checkNewSpriteCostumeThisFrame(octopusId);
  }, "There was an event, but the octopus sprite didn't change costume!");
```
 # <a name="eventValidation">Event Validation</a>
## Functions

<dl>
<dt><a href="#checkNumClickedSprites">checkNumClickedSprites(n)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks for the number of <strong>unique</strong> sprites that have been clicked over the course of the entire level.</p>
</dd>
<dt><a href="#checkNumTouchedSprites">checkNumTouchedSprites(n)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks for the number of <strong>unique</strong> sprites that have been touched over the course of the entire level.</p>
</dd>
<dt><a href="#checkNewEventThisFrame">checkNewEventThisFrame()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a new event happened this frame</p>
</dd>
<dt><a href="#checkSpriteClickedThisFrame">checkSpriteClickedThisFrame()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a sprite was clicked this frame</p>
</dd>
<dt><a href="#checkSpriteTouchedThisFrame">checkSpriteTouchedThisFrame()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a sprite was touched this frame</p>
</dd>
<dt><a href="#checkThisSpriteTouchedThisFrame">checkThisSpriteTouchedThisFrame(spriteId)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a particular sprite was touched this frame</p>
</dd>
<dt><a href="#checkThisSpriteClickedThisFrame">checkThisSpriteClickedThisFrame(spriteId)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a particular sprite was clicked this frame</p>
</dd>
<dt><a href="#checkNewBackground">checkNewBackground()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if the background changed from the previous version. Designed to be used to check with an event</p>
</dd>
<dt><a href="#checkAtLeastNEvents">checkAtLeastNEvents(n)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if at least n events have occured through the running of the level</p>
</dd>
<dt><a href="#checkPromptWithEvent">checkPromptWithEvent()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if Checks if a prompt appeared with an event</p>
</dd>
<dt><a href="#checkTheseTwoSpriteCostumesTouched">checkTheseTwoSpriteCostumesTouched(costume1, costume2)</a> ⇒ <code>boolean</code></dt>
<dd><p>Returns whether two specific sprite costumes are touching, such as wanting to check that a certain sprite interacted with a another specific</p>
</dd>
<dt><a href="#trackSpriteSpeech">trackSpriteSpeech(spriteId)</a></dt>
<dd><p>Updates current sprite speech for given sprite id. Meant to be called every frame, similar to getHelperVars()</p>
</dd>
<dt><a href="#updatePrevSpriteSpeech">updatePrevSpriteSpeech(spriteId)</a></dt>
<dd><p>Keeps track of previous frame sprite speech. Meant to be called just before the end of the validation loop, similar to updatePrevious();</p>
</dd>
<dt><a href="#checkNewSpriteSpeakThisFrame">checkNewSpriteSpeakThisFrame(spriteId)</a></dt>
<dd><p>Checks if the sprite&#39;s speech changed this frame, either because started speaking or because saying something new</p>
</dd>
<dt><a href="#trackSpriteCostume">trackSpriteCostume(spriteId)</a></dt>
<dd><p>Updates current sprite costume for given sprite id. Meant to be called every frame, similar to getHelperVars()</p>
</dd>
<dt><a href="#updatePrevSpriteCostume">updatePrevSpriteCostume(spriteId)</a></dt>
<dd><p>Keeps track of previous frame sprite costume. Meant to be called just before the end of the validation loop, similar to updatePrevious();</p>
</dd>
<dt><a href="#checkNewSpriteCostumeThisFrame">checkNewSpriteCostumeThisFrame(spriteId)</a></dt>
<dd><p>Checks if the sprite&#39;s costume changed this frame</p>
</dd>
</dl>

<a name="checkNumClickedSprites"></a>

## checkNumClickedSprites(n) ⇒ <code>boolean</code>
Checks for the number of **unique** sprites that have been clicked over the course of the entire level.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if at least n sprites have been clicked throughout the level, false otherwise  
**See**: [Click here for example - Click 2 sprites level](https://levelbuilder-studio.code.org/levels/41269/)  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>number</code> | number of unique click events to test for |

**Example**  
```js
addCriteria(function() {
    return checkNumClickedSprites(2);
  }, "clickAllSprites");
```
<a name="checkNumTouchedSprites"></a>

## checkNumTouchedSprites(n) ⇒ <code>boolean</code>
Checks for the number of **unique** sprites that have been touched over the course of the entire level.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if at least n sprites have been touched throughout the level, false otherwise  
**See**: [Click here for example - Touch all landmarks level](https://levelbuilder-studio.code.org/levels/41466/)  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>number</code> | number of unique click events to test for |

**Example**  
```js
addCriteria(function() {
    return checkNumTouchedSprites(2);
  }, "touchAllSprites");
```
<a name="checkNewEventThisFrame"></a>

## checkNewEventThisFrame() ⇒ <code>boolean</code>
Checks if a new event happened this frame

**Kind**: global function  
**Returns**: <code>boolean</code> - true if a new event happened this frame, and false otherwise  
**Example**  
```js
addCriteria(function() {
    return checkNewEventThisFrame();
  }, "noEvent");
```
<a name="checkSpriteClickedThisFrame"></a>

## checkSpriteClickedThisFrame() ⇒ <code>boolean</code>
Checks if a sprite was clicked this frame

**Kind**: global function  
**Returns**: <code>boolean</code> - true if a sprite was clicked this frame, and false otherwise  
**Example**  
```js
addCriteria(function() {
    return checkSpriteClickedThisFrame();
  }, "noSpriteClicked");
```
<a name="checkSpriteTouchedThisFrame"></a>

## checkSpriteTouchedThisFrame() ⇒ <code>boolean</code>
Checks if a sprite was touched this frame

**Kind**: global function  
**Returns**: <code>boolean</code> - true if a sprite was touched this frame, and false otherwise  
**Example**  
```js
addCriteria(function() {
    return checkSpriteTouchedThisFrame();
  }, "noSpriteTouched");
```
<a name="checkThisSpriteTouchedThisFrame"></a>

## checkThisSpriteTouchedThisFrame(spriteId) ⇒ <code>boolean</code>
Checks if a particular sprite was touched this frame

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the specific sprite was touched this frame, and false otherwise  
**See**: [Click here for example - Check touching most recent landmark](https://levelbuilder-studio.code.org/levels/41281/)  

| Param | Description |
| --- | --- |
| spriteId | the sprite to check if it was touched, usually accessed via spriteIds[] array |

**Example**  
```js
addCriteria(function() {
    return spriteIds.length >= 3 && checkThisSpriteTouchedThisFrame(spriteIds[2]);
  }, "cscLandmarkMostRecent");
```
<a name="checkThisSpriteClickedThisFrame"></a>

## checkThisSpriteClickedThisFrame(spriteId) ⇒ <code>boolean</code>
Checks if a particular sprite was clicked this frame

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the specific sprite was clicked this frame, and false otherwise  
**See**: [Click here for example - Check if Hank says something when clicked](https://levelbuilder-studio.code.org/levels/41265/)  

| Param | Description |
| --- | --- |
| spriteId | the sprite to check if it was touched, usually accessed via spriteIds[] array |

**Example**  
```js
addCriteria(function() {
    return spriteIds.length >= 2 && checkThisSpriteClickedThisFrame(spriteIds[1]);
  }, "cscBookcoverNoClick");
```
<a name="checkNewBackground"></a>

## checkNewBackground() ⇒ <code>boolean</code>
Checks if the background changed from the previous version. Designed to be used to check with an event

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the background changed from the previous frame  
**See**: [Click here for example - Check if storytellers change background](https://levelbuilder-studio.code.org/levels/41464/)  
**Example**  
```js
//For second sprite: check that the background changed when we touch the sprite
  addCriteria(function() {
    return spriteIds.length >= 3 && checkThisSpriteTouchedThisFrame(spriteIds[1]) && checkNewBackground();
  }, "cscLandmarkBackgroundStoryteller");

  //For third sprite: check that the background changed
  addCriteria(function() {
    return spriteIds.length >= 3 && checkThisSpriteTouchedThisFrame(spriteIds[2]) && checkNewBackground();
  }, "cscLandmarkBackgroundStoryteller");  // include i18n feedback string
```
<a name="checkAtLeastNEvents"></a>

## checkAtLeastNEvents(n) ⇒ <code>boolean</code>
Checks if at least n events have occured through the running of the level

**Kind**: global function  
**Returns**: <code>boolean</code> - true if at least _n_ events have been detected  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>number</code> | the number of events to check for |

**Example**  
```js
addCriteria(function() {
   return checkAtLeastNEvents(1);
 }, "noEvents");
```
<a name="checkPromptWithEvent"></a>

## checkPromptWithEvent() ⇒ <code>boolean</code>
Checks if Checks if a prompt appeared with an event

**Kind**: global function  
**Returns**: <code>boolean</code> - true if a prompt is detected with an event  
**Example**  
```js
addCriteria(function() {
   return checkAtLeastNEvents(1);
 }, "noEvents");
```
<a name="checkTheseTwoSpriteCostumesTouched"></a>

## checkTheseTwoSpriteCostumesTouched(costume1, costume2) ⇒ <code>boolean</code>
Returns whether two specific sprite costumes are touching, such as wanting to check that a certain sprite interacted with a another specific

**Kind**: global function  
**Returns**: <code>boolean</code> - Whether or not two sprites with these costumes are touching  
**See**: [Click here for example - checking for an octopus adapting to its environment](https://levelbuilder-studio.code.org/levels/47067/)  

| Param | Description |
| --- | --- |
| costume1 | A string of one costume to check |
| costume2 | A string of one costume to check |

**Example**  
```js
addCriteria(function() {
    var octopusId = getExactlyOneSpriteIdFromCostumes(["octopus_green", "octopus_purple", "octopus_red"]);
    return checkSpriteTouchedThisFrame() && checkNewSpriteCostumeThisFrame(octopusId) &&
      	  (checkTheseTwoSpriteCostumesTouched("octopus_green", "underseadeco_34") || 
          checkTheseTwoSpriteCostumesTouched("octopus_red", "underseadeco_25") ||
          checkTheseTwoSpriteCostumesTouched("octopus_purple", "underseadeco_24"));
  }, "cscAdaptationsMoveOctopusToPlant");
```
<a name="trackSpriteSpeech"></a>

## trackSpriteSpeech(spriteId)
Updates current sprite speech for given sprite id. Meant to be called every frame, similar to getHelperVars()

**Kind**: global function  
**See**: [Click here - checking if a sprite speaks with a prompt](https://levelbuilder-studio.code.org/levels/42305/)  

| Param | Type | Description |
| --- | --- | --- |
| spriteId | <code>number</code> | the id of the sprite to track, usually by passing an index of the spriteIds object |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();

  addCriteria(function() {
    //Check that a sprite started speaking the same frame a prompt was answered
    return checkPromptUpdatedThisFrame() && checkNewSpriteSpeakThisFrame(spriteIds[0]);
  }, "cscFunctionsAddSpeachToPrompt");
}
getHelperVars();
trackSpriteSpeech(spriteIds[0]); // <-------------
check();
updatePrevSpriteSpeech(spriteIds[0]);
updatePrevious();
```
<a name="updatePrevSpriteSpeech"></a>

## updatePrevSpriteSpeech(spriteId)
Keeps track of previous frame sprite speech. Meant to be called just before the end of the validation loop, similar to updatePrevious();

**Kind**: global function  
**See**: [Click here - checking if a sprite speaks with a prompt](https://levelbuilder-studio.code.org/levels/42305/)  

| Param | Type | Description |
| --- | --- | --- |
| spriteId | <code>number</code> | the id of the sprite to track, usually by passing an index of the spriteIds object |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();

  addCriteria(function() {
    //Check that a sprite started speaking the same frame a prompt was answered
    return checkPromptUpdatedThisFrame() && checkNewSpriteSpeakThisFrame(spriteIds[0]);
  }, "cscFunctionsAddSpeachToPrompt");
}
getHelperVars();
trackSpriteSpeech(spriteIds[0]);
check();
updatePrevSpriteSpeech(spriteIds[0]); // <-------------
updatePrevious();
```
<a name="checkNewSpriteSpeakThisFrame"></a>

## checkNewSpriteSpeakThisFrame(spriteId)
Checks if the sprite's speech changed this frame, either because started speaking or because saying something new

**Kind**: global function  
**See**: [Click here - checking if a sprite speaks with a prompt](https://levelbuilder-studio.code.org/levels/42305/)  

| Param | Type | Description |
| --- | --- | --- |
| spriteId | <code>number</code> | the id of the sprite to track, usually by passing an index of the spriteIds object |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();

  addCriteria(function() {
    //Check that a sprite started speaking the same frame a prompt was answered
    return checkPromptUpdatedThisFrame() && checkNewSpriteSpeakThisFrame(spriteIds[0]); // <-------------
  }, "cscFunctionsAddSpeachToPrompt");
}
getHelperVars();
trackSpriteSpeech(spriteIds[0]);
check();
updatePrevSpriteSpeech(spriteIds[0]); 
updatePrevious();
```
<a name="trackSpriteCostume"></a>

## trackSpriteCostume(spriteId)
Updates current sprite costume for given sprite id. Meant to be called every frame, similar to getHelperVars()

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| spriteId | <code>number</code> | the id of the sprite to track, usually by passing an index of the spriteIds object |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious(); 
  addCriteria(function() {
    //update to the criteria you want
    return minimumSprites(1) && checkThisSpriteClickedThisFrame(spriteIds[0]) && checkNewSpriteCostumeThisFrame(spriteIds[0]);
  }, "Make sure you change the costume of your sprite!");
}
getHelperVars();
trackSpriteCostume(spriteIds[0]); // <-------
check();
updatePrevSpriteCostume(spriteIds[0]);
updatePrevious();
```
<a name="updatePrevSpriteCostume"></a>

## updatePrevSpriteCostume(spriteId)
Keeps track of previous frame sprite costume. Meant to be called just before the end of the validation loop, similar to updatePrevious();

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| spriteId | <code>number</code> | the id of the sprite to track, usually by passing an index of the spriteIds object |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious(); 
  addCriteria(function() {
    //update to the criteria you want
    return minimumSprites(1) && checkThisSpriteClickedThisFrame(spriteIds[0]) && checkNewSpriteCostumeThisFrame(spriteIds[0]);
  }, "Make sure you change the costume of your sprite!");
}
getHelperVars();
trackSpriteCostume(spriteIds[0]); 
check();
updatePrevSpriteCostume(spriteIds[0]); // <-------
updatePrevious();
```
<a name="checkNewSpriteCostumeThisFrame"></a>

## checkNewSpriteCostumeThisFrame(spriteId)
Checks if the sprite's costume changed this frame

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| spriteId | <code>number</code> | the id of the sprite to track, usually by passing an index of the spriteIds object |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious(); 
  addCriteria(function() {
    //update to the criteria you want
    return minimumSprites(1) && checkThisSpriteClickedThisFrame(spriteIds[0]) && checkNewSpriteCostumeThisFrame(spriteIds[0]); // <-------
  }, "Make sure you change the costume of your sprite!");
}
getHelperVars();
trackSpriteCostume(spriteIds[0]); 
check();
updatePrevSpriteCostume(spriteIds[0]); 
updatePrevious();
```
 # <a name="promptPrintValidation">Prompt & Print Validation</a>
## Functions

<dl>
<dt><a href="#checkAtLeastNPrints">checkAtLeastNPrints(n)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if there are at least n things printed using the print block</p>
</dd>
<dt><a href="#checkAtLeastNPromptsAnswered">checkAtLeastNPromptsAnswered(n)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks that there&#39;s at least N prompts have been answered in the workspace. This only works after the prompt appears on the screen -
   for example, if a level has 3 prompts but they&#39;re all in events, the user needs to activate all 3 events first before we can
   detect the 3 prompts.</p>
</dd>
<dt><a href="#checkAllPromptVariablesSet">checkAllPromptVariablesSet()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks that all the prompt variables have been set by a student in the level (ie: are not still ???). This function can be called in multiple criteria functions, especially if multiple prompts are used in a level (ie: once when the first prompt is answered, then again when the second prompt is answered).</p>
</dd>
<dt><a href="#checkPromptUpdatedThisFrame">checkPromptUpdatedThisFrame()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a prompt was answered this frame. If the level has a <code>when [X] answered</code> block, this will be true and we can validate if other things happened with the event</p>
</dd>
</dl>

<a name="checkAtLeastNPrints"></a>

## checkAtLeastNPrints(n) ⇒ <code>boolean</code>
Checks if there are at least n things printed using the print block

**Kind**: global function  
**Returns**: <code>boolean</code> - true if at least _n_ print logs are detected  
**See**

- [Click here for example - Check for prints when run](https://levelbuilder-studio.code.org/levels/41262/)
- [Click here for example - Check for prints after an event](https://levelbuilder-studio.code.org/levels/41267)


| Param | Type | Description |
| --- | --- | --- |
| n | <code>number</code> | the number of print statements to check for |

**Example**  
```js
addCriteria(function() {
   return checkAtLeastNPrints(1);
 }, "addPrintBlock");
```
<a name="checkAtLeastNPromptsAnswered"></a>

## checkAtLeastNPromptsAnswered(n) ⇒ <code>boolean</code>
Checks that there's at least N prompts have been answered in the workspace. This only works after the prompt appears on the screen -
   for example, if a level has 3 prompts but they're all in events, the user needs to activate all 3 events first before we can
   detect the 3 prompts.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if at least _n_ prompts are detected  
**See**: [Click here for example - Check for a prompt after a click event](https://levelbuilder-studio.code.org/levels/41267/)  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>number</code> | the number of prompts to check for |

**Example**  
```js
addCriteria(function() {
   return checkAtLeastNPromptsAnswered(1);
 }, "cscBookcoverNoPromptAnswered");
```
<a name="checkAllPromptVariablesSet"></a>

## checkAllPromptVariablesSet() ⇒ <code>boolean</code>
Checks that all the prompt variables have been set by a student in the level (ie: are not still ???). This function can be called in multiple criteria functions, especially if multiple prompts are used in a level (ie: once when the first prompt is answered, then again when the second prompt is answered).

**Kind**: global function  
**Returns**: <code>boolean</code> - true if all prompt variables are not ???; false if any of them are ???  
**See**: [Click here for example - check the prompt variable changed](https://levelbuilder-studio.code.org/levels/42304/)  
**Example**  
```js
addCriteria(function() {
   return checkAllPromptVariablesSet();
 }, "cscFunctionsUpdatePromptVariable");
```
<a name="checkPromptUpdatedThisFrame"></a>

## checkPromptUpdatedThisFrame() ⇒ <code>boolean</code>
Checks if a prompt was answered this frame. If the level has a `when [X] answered` block, this will be true and we can validate if other things happened with the event

**Kind**: global function  
**Returns**: <code>boolean</code> - true if a prompt was asked or answered this frame; false otherwise  
**See**: [Click here for example - checking when a prompt has been answered](https://levelbuilder-studio.code.org/levels/42305/)  
**Example**  
```js
addCriteria(function() {
   //Assumes there's a variable called output.
   //This will be true if someone answered a prompt and the output variable got updated to not be 0 (assuming it was 0 before)
   return checkPromptUpdatedThisFrame() && output != 0;
 }, "");
```
# <a name="worldValidation">World Validation</a>
<a name="checkSetBackground"></a>

## checkSetBackground() ⇒ <code>boolean</code>
Checks if the background was set to something. Designed to be implemented in levels without any background block, so setting background for first time

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the background exists  
**See**: [Click here for example - Check background in first level](https://levelbuilder-studio.code.org/levels/41257/)  
**Example**  
```js
addCriteria(function() {
   return checkSetBackground();
 }, "spritelabFeedbackChangeBackgroundColor");
```
# <a name="variableFunction">Variable and Function Validation</a>
## Functions

<dl>
<dt><a href="#trackStudentVariable">trackStudentVariable(variableName)</a></dt>
<dd><p>Updates value of a student variable. Meant to be called every frame, similar to getHelperVars()</p>
</dd>
<dt><a href="#updateStudentVariable">updateStudentVariable(variableName)</a></dt>
<dd><p>Keeps track of previous frame variable. Meant to be called just before the end of the validation loop, similar to updatePrevious();</p>
</dd>
<dt><a href="#checkStudentVariableChangedThisFrame">checkStudentVariableChangedThisFrame(variableName)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if the variable changed this frame</p>
</dd>
<dt><a href="#checkLastPrintStatementContains">checkLastPrintStatementContains(string)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks that the last thing printed by the user contains a given string. For example, if this criterion function was passed the string &quot;example&quot;, then the criterion function would return true if the user printed &quot;this is an example&quot; or &quot;example&quot; but not &quot;examp&quot;.</p>
</dd>
<dt><a href="#checkInteractiveSpriteMovement">checkInteractiveSpriteMovement()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks that a user caused a sprite to move with the arrow keys by detecting arrow keypresses and comparing the position of each sprite between the previous and current frames.</p>
</dd>
<dt><a href="#checkSpriteMoved">checkSpriteMoved()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks that a sprite has been moved from their default position in one given dimension by a given amount.</p>
</dd>
</dl>

<a name="trackStudentVariable"></a>

## trackStudentVariable(variableName)
Updates value of a student variable. Meant to be called every frame, similar to getHelperVars()

**Kind**: global function  
**See**: [Click here for example level](https://levelbuilder-studio.code.org/levels/42308/)  

| Param | Type | Description |
| --- | --- | --- |
| variableName | <code>string</code> | the name of the variable we want to track |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(250);
  setDelayTime(150);
  setupPrevious();

  addCriteria(function() {
    //Check we clicked the sprite and the output variable changed
    return checkThisSpriteClickedThisFrame(spriteIds[0]) && checkStudentVariableChangedThisFrame("output");
  }, "cscFunctionsNoFunctionBlock");

}
getHelperVars();
drawHandsOnUnclickedSprites(0);
trackStudentVariable("output"); // <--------
check();
updateStudentVariable("output");
updatePrevious();
```
<a name="updateStudentVariable"></a>

## updateStudentVariable(variableName)
Keeps track of previous frame variable. Meant to be called just before the end of the validation loop, similar to updatePrevious();

**Kind**: global function  
**See**: [Click here for example level](https://levelbuilder-studio.code.org/levels/42308/)  

| Param | Type | Description |
| --- | --- | --- |
| variableName | <code>string</code> | the name of the variable we want to update |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(250);
  setDelayTime(150);
  setupPrevious();

  addCriteria(function() {
    //Check we clicked the sprite and the output variable changed
    return checkThisSpriteClickedThisFrame(spriteIds[0]) && checkStudentVariableChangedThisFrame("output");
  }, "cscFunctionsNoFunctionBlock");

}
getHelperVars();
drawHandsOnUnclickedSprites(0);
trackStudentVariable("output"); 
check();
updateStudentVariable("output"); // <--------
updatePrevious();
```
<a name="checkStudentVariableChangedThisFrame"></a>

## checkStudentVariableChangedThisFrame(variableName) ⇒ <code>boolean</code>
Checks if the variable changed this frame

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the variable changed this frame; false if it didn't.  
**See**: [Click here for example level](https://levelbuilder-studio.code.org/levels/42308/)  

| Param | Type | Description |
| --- | --- | --- |
| variableName | <code>string</code> | the name of the variable we want to check |

**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(250);
  setDelayTime(150);
  setupPrevious();

  addCriteria(function() {
    //Check we clicked the sprite and the output variable changed
    return checkThisSpriteClickedThisFrame(spriteIds[0]) && checkStudentVariableChangedThisFrame("output"); // <--------
  }, "cscFunctionsNoFunctionBlock");

}
getHelperVars();
drawHandsOnUnclickedSprites(0);
trackStudentVariable("output");
check();
updateStudentVariable("output");
updatePrevious();
```
<a name="checkLastPrintStatementContains"></a>

## checkLastPrintStatementContains(string) ⇒ <code>boolean</code>
Checks that the last thing printed by the user contains a given string. For example, if this criterion function was passed the string "example", then the criterion function would return true if the user printed "this is an example" or "example" but not "examp".

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the statement printed by a print block contains <string>  
**See**: [Click here for example](https://levelbuilder-studio.code.org/levels/43122)  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | the string to search for in the last print statement |

**Example**  
```js
addCriteria(function() {
   return checkLastPrintStatementContains(example);
 }, "genericFailure");
```
<a name="checkInteractiveSpriteMovement"></a>

## checkInteractiveSpriteMovement() ⇒ <code>boolean</code>
Checks that a user caused a sprite to move with the arrow keys by detecting arrow keypresses and comparing the position of each sprite between the previous and current frames.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the any sprite moved in the same frame that a user pressed an arrow key  
**See**: [Click here for example](https://levelbuilder-studio.code.org/levels/43127)  
**Example**  
```js
addCriteria(function() {
   return checkInteractiveSpriteMovement()
 }, "genericFailure");
```
<a name="checkSpriteMoved"></a>

## checkSpriteMoved() ⇒ <code>boolean</code>
Checks that a sprite has been moved from their default position in one given dimension by a given amount.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the sprite with the given `spriteID` moved an `amount` of pixels in a given `direction`  
**See**: [Click here for example](https://levelbuilder-studio.code.org/levels/44327?show_callouts=1)  
**Example**  
```js
if (World.frameCount == 1) {

  setFailTime(400); // Frames to wait before failing student
  setDelayTime(90); // Frames to wait after success before stopping program
  setupPrevious(); //Defines the validationProps.previous{} object. To use it, call updatePrevious() at the end of this box
  
  addCriteria(function() {
    return spriteIds.length >= 1 && checkSpriteMoved(spriteIds[0], 'x', 30);
  }, "didntMoveUp");  // include i18n feedback string

}
getHelperVars();
check();
updatePrevious();
```
