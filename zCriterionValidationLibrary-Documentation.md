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
<dt><a href="#drawHandsOnUnclickedSprites">drawHandsOnUnclickedSprites()</a></dt>
<dd><p>Displays animated hands on sprites that need to be clicked to complete a level</p>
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
<a name="drawHandsOnUnclickedSprites"></a>

## drawHandsOnUnclickedSprites()
Displays animated hands on sprites that need to be clicked to complete a level

**Kind**: global function  
**See**: [Sprite Click Example](https://levelbuilder-studio.code.org/levels/41269)  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious(); //<-----------

  addCriteria(function() {
    return checkNumClickedSprites(2);
  }, "clickAllSprites");

}
getHelperVars();
drawHandsOnUnclickedSprites(); // <-----------
check();
updatePrevious();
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
</dl>

<a name="checkMovedSpritePin"></a>

## checkMovedSpritePin(spriteId) ⇒ <code>boolean</code>
Checks if a particular sprite was moved from the default (200, 200) location in a level

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the specific sprite was moved before the level started, and false otherwise  
**See**: [Check if we move the sprite](https://levelbuilder-studio.code.org/levels/41259/)  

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
**See**: [Check if we resized a sprite](https://levelbuilder-studio.code.org/levels/41221/)  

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
**See**: [Add a landmark](https://levelbuilder-studio.code.org/levels/41276/)  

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
**See**: [Make your characters say something](https://levelbuilder-studio.code.org/levels/41231/)  

| Param | Description |
| --- | --- |
| spriteId | the sprite to check if it is speaking, usually accessed via spriteIds[] array |

**Example**  
```js
addCriteria(function() {
    return checkSpriteSpeech(spriteIds[0]);
  }, "noSpeech");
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
</dl>

<a name="checkNumClickedSprites"></a>

## checkNumClickedSprites(n) ⇒ <code>boolean</code>
Checks for the number of **unique** sprites that have been clicked over the course of the entire level.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if at least n sprites have been clicked throughout the level, false otherwise  
**See**: [Click 2 sprites level](https://levelbuilder-studio.code.org/levels/41269/)  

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
**See**: [Touch all landmarks level](https://levelbuilder-studio.code.org/levels/41466/)  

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
**See**: [Check touching most recent landmark](https://levelbuilder-studio.code.org/levels/41281/)  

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
**See**: [Check if Hank says something when clicked](https://levelbuilder-studio.code.org/levels/41265/)  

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
**See**: [Check if storytellers change background](https://levelbuilder-studio.code.org/levels/41464/)  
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
</dl>

<a name="checkAtLeastNPrints"></a>

## checkAtLeastNPrints(n) ⇒ <code>boolean</code>
Checks if there are at least n things printed using the print block

**Kind**: global function  
**Returns**: <code>boolean</code> - true if at least _n_ print logs are detected  
**See**

- [Check for prints when run](https://levelbuilder-studio.code.org/levels/41262/)
- [Check for prints after an event](https://levelbuilder-studio.code.org/levels/41267)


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
**See**: [Check for a prompt after a click event](https://levelbuilder-studio.code.org/levels/41267/)  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>number</code> | the number of prompts to check for |

**Example**  
```js
addCriteria(function() {
   return checkAtLeastNPromptsAnswered(1);
 }, "cscBookcoverNoPromptAnswered");
```
# <a name="worldValidation">World Validation</a>
<a name="checkSetBackground"></a>

## checkSetBackground() ⇒ <code>boolean</code>
Checks if the background was set to something. Designed to be implemented in levels without any background block, so setting background for first time

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the background exists  
**See**: [Check background in first level](https://levelbuilder-studio.code.org/levels/41257/)  
**Example**  
```js
addCriteria(function() {
   return checkSetBackground();
 }, "spritelabFeedbackChangeBackgroundColor");
```
