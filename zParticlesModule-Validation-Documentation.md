# zParticlesModule Helper Library Documentation

Make sure you add the `zParticlesModule` library to your level. **Use Ctrl+Click** to add the library to your level!

**Prerequisite:** You also need the `zCriterionValidationLibrary` library in your level too. **Use Ctrl+Click** to add the library to your level!

- <a href="#validationTemplate">Validation Template</a>
- <a href="#helperFunctions">Helper Functions</a>
- <a href="#validationFunctions">Validation Functions</a>

# <a name="validationTemplate">Validation Template</a>
Copy-and-paste this into each level you want to validate using this library

```javascript
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();
  setupParticlesValidation(); // <-----------

  // addCriteria functions here

}
getHelperVars(); 
check();
updatePrevious();
updateParticlesValidation();
```

# <a name="helperFunctions">Helper Functions</a>
## Functions

<dl>
<dt><a href="#setupParticlesValidation">setupParticlesValidation()</a></dt>
<dd><p>Adds special variables to track specific behaviors with special particles blocks
created in the <a href="https://levelbuilder-studio.code.org/pools/ParticlesBlocks/blocks">ParticlesBlocks</a> pool. This function is designed to be called <strong>just once, inside the if-statment</strong> when writing validation code.</p>
</dd>
<dt><a href="#updateParticlesValidation">updateParticlesValidation()</a></dt>
<dd><p>Keeps track of <code>previous</code> state of specific variables for the special particles blocks. This function is designed to be called <strong>every frame, outside the if-statement</strong> when writing validation code.</p>
</dd>
<dt><a href="#checkValidation">checkValidation()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if we&#39;re in a level that involves validation. This function is designed to be called <strong>within the helper code for a custom block, <em>not</em> in validation code itself</strong>.</p>
</dd>
<dt><a href="#addParticlesBlock">addParticlesBlock(blockObj)</a></dt>
<dd><p>Adds a new custom block to the special variable keeping track of things for the special particles blocks. The block should be an object with properties, but the specific format can be whatever makes the most sense <strong>as long as it&#39;s consistent</strong>. This function is designed to be called <strong>within the helper code for a custom block, <em>not</em> in validation code itself</strong>.</p>
</dd>
</dl>

<a name="setupParticlesValidation"></a>

## setupParticlesValidation()
Adds special variables to track specific behaviors with special particles blocks
created in the [ParticlesBlocks](https://levelbuilder-studio.code.org/pools/ParticlesBlocks/blocks) pool. This function is designed to be called **just once, inside the if-statment** when writing validation code.

**Kind**: global function  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();
  setupParticlesValidation(); // <-----------

  // addCriteria functions here

}
getHelperVars(); 
check();
updatePrevious();
updateParticlesValidation();
```
<a name="updateParticlesValidation"></a>

## updateParticlesValidation()
Keeps track of `previous` state of specific variables for the special particles blocks. This function is designed to be called **every frame, outside the if-statement** when writing validation code.

**Kind**: global function  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();
  setupParticlesValidation(); 

  // addCriteria functions here

}
getHelperVars(); 
check();
updatePrevious();
updateParticlesValidation(); // <-----------
```
<a name="checkValidation"></a>

## checkValidation() ⇒ <code>boolean</code>
Checks if we're in a level that involves validation. This function is designed to be called **within the helper code for a custom block, _not_ in validation code itself**.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if we're in a level we want to validate and false otherwise. Does _not_ check if the zParticlesModule helper library has been added to the level.  
**See**: [statesOfMatter Custom Block](https://levelbuilder-studio.code.org/pools/ParticlesBlocks/blocks/ParticlesBlocks_statesOfMatter2/edit)  
**Example**  
```js
function statesOfMatter2(costume, behaviorStr) {
    //For Validation
    if(typeof checkValidation === 'function' && checkValidation()) { // <---------
      var newBlockObj = {
        blockName: 'statesOfMatter',
        costume: costume,
        matter: behaviorStr
      };
      addParticlesBlock(newBlockObj);
    }
	//Function
	// Code omitted for brevity 
}
```
<a name="addParticlesBlock"></a>

## addParticlesBlock(blockObj)
Adds a new custom block to the special variable keeping track of things for the special particles blocks. The block should be an object with properties, but the specific format can be whatever makes the most sense **as long as it's consistent**. This function is designed to be called **within the helper code for a custom block, _not_ in validation code itself**.

**Kind**: global function  
**See**: [statesOfMatter Custom Block](https://levelbuilder-studio.code.org/pools/ParticlesBlocks/blocks/ParticlesBlocks_statesOfMatter2/edit)  

| Param | Type | Description |
| --- | --- | --- |
| blockObj | <code>object</code> | an object representing a custom block in this level. |

**Example**  
```js
function statesOfMatter2(costume, behaviorStr) {
    //For Validation
    if(typeof checkValidation === 'function' && checkValidation()) {
      var newBlockObj = { // <----- new block object
        blockName: 'statesOfMatter',
        costume: costume,
        matter: behaviorStr
      };
      addParticlesBlock(newBlockObj); <------
    }
	//Function
	// Code omitted for brevity 
}
```
# <a name="ValidationFunctions">Validation Functions</a>
## Functions

<dl>
<dt><a href="#getParticlesBlocks">getParticlesBlocks()</a> ⇒ <code>array</code></dt>
<dd><p>Gets the current block log for the custom particles blocks.</p>
</dd>
<dt><a href="#checkNewParticlesBlockThisFrame">checkNewParticlesBlockThisFrame()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a new particles block was used with an event.</p>
</dd>
<dt><a href="#getMostRecentParticlesBlock">getMostRecentParticlesBlock()</a> ⇒ <code>Object</code></dt>
<dd><p>Gets the most recent particles block object that occurred</p>
</dd>
<dt><a href="#checkThisParticlesBlockThisFrame">checkThisParticlesBlockThisFrame(blockName)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a specific particles block was used with an event.</p>
</dd>
</dl>

<a name="getParticlesBlocks"></a>

## getParticlesBlocks() ⇒ <code>array</code>
Gets the current block log for the custom particles blocks.

**Kind**: global function  
**Returns**: <code>array</code> - An array of the blocks that have occurred so far in the level. Each element of the array is an object in a specific format.  
**See**: [Click here for an example level that uses this function](https://levelbuilder-studio.code.org/levels/42619)  
**Example**  
```js
addCriteria(function() {
  var particlesBlocks = getParticlesBlocks();
  return particlesBlocks.length >= 1;
}, "noParticlesBlocks");
```
<a name="checkNewParticlesBlockThisFrame"></a>

## checkNewParticlesBlockThisFrame() ⇒ <code>boolean</code>
Checks if a new particles block was used with an event.

**Kind**: global function  
**Returns**: <code>boolean</code> - True if the particles block was used with an event, false otherwise  
**See**: [Click here for an example level that uses this function](https://levelbuilder-studio.code.org/levels/42650/)  
**Example**  
```js
addCriteria(function() {
  //Check if the first sprite had an event that caused a particles block to run
  return checkThisSpriteClickedThisFrame(spriteIds[0]) && checkNewParticlesBlockThisFrame();
}, "noParticlesBlocks");
```
<a name="getMostRecentParticlesBlock"></a>

## getMostRecentParticlesBlock() ⇒ <code>Object</code>
Gets the most recent particles block object that occurred

**Kind**: global function  
**Returns**: <code>Object</code> - The particles block object, which always has a `blockName` property but the other properties may vary based on the block.  
**See**: [Click here for an example level that uses this function](https://levelbuilder-studio.code.org/levels/42650/)  
**Example**  
```js
addCriteria(function() {
  //Check if a statesOfMatter block was set to a gas behavior
  var block = getMostRecentParticlesBlock();
  return block.blockName == "statesOfMatter" && block.matter == "gas";
}, "wrongStateOfMatter");
```
**Example**  
```js
addCriteria(function() {
  //Check if a statesOfMatter block was set to a gas behavior when a sprite was clicked
  var block = getMostRecentParticlesBlock();
  return checkNewParticlesBlockThisFrame() && block.blockName == "statesOfMatter" && block.matter == "gas";
}, "noParticlesBlockWithClick");
```
<a name="checkThisParticlesBlockThisFrame"></a>

## checkThisParticlesBlockThisFrame(blockName) ⇒ <code>boolean</code>
Checks if a specific particles block was used with an event.

**Kind**: global function  
**Returns**: <code>boolean</code> - True if the particles block was used with an event, false otherwise  

| Param | Type | Description |
| --- | --- | --- |
| blockName | <code>String</code> | the name of the block. Must be the same as the hard-coded name used when creating block objects within the block helper function (see addParticlesBlock() for an example) |

**Example**  
```js
addCriteria(function() {
  //Check if the first sprite caused a represent block to trigger
  return checkThisSpriteClickedThisFrame(spriteIds[0]) && checkThisParticlesBlockThisFrame("statesOfMatter");
}, "noParticlesBlocks");
```