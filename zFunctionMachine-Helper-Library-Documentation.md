# zFunctioinMachine Helper Library Documentation

- <a href="#helperFunctions">Helper Functions</a>
- <a href="#validationFunctions">Validation Functions</a>

# <a name="helperFunctions">Helper Functions</a>
## Functions

<dl>
<dt><a href="#setupFunctionValidation">setupFunctionValidation()</a></dt>
<dd><p>Adds special variables to track specific behaviors with special function machine blocks
created in the <a href="https://levelbuilder-studio.code.org/pools/FunctionBlocks/blocks">FunctionBlocks</a> pool. This function is designed to be called <strong>just once, inside the if-statment</strong> when writing validation code.</p>
</dd>
<dt><a href="#updateFunctionValidation">updateFunctionValidation()</a></dt>
<dd><p>Keeps track of <code>previous</code> state of specific variables for the special function machine blocks. This function is designed to be called <strong>every frame, outside the if-statement</strong> when writing validation code.</p>
</dd>
<dt><a href="#checkValidation">checkValidation()</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if we&#39;re in a level that involves validation. This function is designed to be called <strong>within the helper code for a custom block, <em>not</em> in validation code itself</strong>.</p>
</dd>
<dt><a href="#addFunctionEvent">addFunctionEvent(eventObj)</a></dt>
<dd><p>Adds a new custom event to the special variable keeping track of things for the special function machine blocks. The event should be an object with properties, but the specific format can be whatever makes the most sense <strong>as long as it&#39;s consistent</strong>. This function is designed to be called <strong>within the helper code for a custom block, <em>not</em> in validation code itself</strong>.</p>
</dd>
</dl>

<a name="setupFunctionValidation"></a>

## setupFunctionValidation()
Adds special variables to track specific behaviors with special function machine blocks
created in the [FunctionBlocks](https://levelbuilder-studio.code.org/pools/FunctionBlocks/blocks) pool. This function is designed to be called **just once, inside the if-statment** when writing validation code.

**Kind**: global function  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();
  setupFunctionValidation(); // <-----------

  // addCriteria functions here

}
getHelperVars(); 
check();
updatePrevious();
updateFunctionValidation();
```
<a name="updateFunctionValidation"></a>

## updateFunctionValidation()
Keeps track of `previous` state of specific variables for the special function machine blocks. This function is designed to be called **every frame, outside the if-statement** when writing validation code.

**Kind**: global function  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();
  setupFunctionValidation(); 

  // addCriteria functions here

}
getHelperVars(); 
check();
updatePrevious();
updateFunctionValidation(); // <-----------
```
<a name="checkValidation"></a>

## checkValidation() ⇒ <code>boolean</code>
Checks if we're in a level that involves validation. This function is designed to be called **within the helper code for a custom block, _not_ in validation code itself**.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if we're in a level we want to validate and has the `zFunctionMachine` helper library imported, and false otherwise  
**Example**  
```js
//This function appears in the [addTwoBlock](https://levelbuilder-studio.code.org/pools/FunctionBlocks/blocks/FunctionBlocks_addTwoBlock/edit) custom block
function addTwoBlock() {
  //For Validation
  if(typeof checkValidation === 'function' && checkValidation()) { // <-------------
    var newEventObj = {
      blockName: 'addTwo',
      input: input
    };
    addFunctionEvent(newEventObj);
  }
  //Function
  input = input + 2;
  output = input;
}
```
<a name="addFunctionEvent"></a>

## addFunctionEvent(eventObj)
Adds a new custom event to the special variable keeping track of things for the special function machine blocks. The event should be an object with properties, but the specific format can be whatever makes the most sense **as long as it's consistent**. This function is designed to be called **within the helper code for a custom block, _not_ in validation code itself**.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| eventObj | <code>object</code> | an object representing a custom event for the custom blocks in this level. |

**Example**  
```js
//This function appears in the [addTwoBlock](https://levelbuilder-studio.code.org/pools/FunctionBlocks/blocks/FunctionBlocks_addTwoBlock/edit) custom block
function addTwoBlock() {
  //For Validation
  if(typeof checkValidation === 'function' && checkValidation()) {
    var newEventObj = { // <---- this is the custom event object
      blockName: 'addTwo',
      input: input
    };
    addFunctionEvent(newEventObj);  // <-------------
  }
  //Function
  input = input + 2;
  output = input;
}
```
# <a name="ValidationFunctions">Validation Functions</a>
<a name="getFunctionEvents"></a>

## getFunctionEvents() ⇒ <code>array</code>
Gets the current event log for the special function events created from custom function machine blocks**.

**Kind**: global function  
**Returns**: <code>array</code> - An array of the events that have occurred so far in the level. Each element of the array is an object in a specific format.  
**Example**  
```js
if(World.frameCount == 1) {
  setFailTime(150);
  setDelayTime(90);
  setupPrevious();
  setupFunctionValidation();

  // addCriteria functions here
  addCriteria(function() {
    var functionEvents = getFunctionEvents(); // <------------
    return functionEvents.length >= 1;
  }, "noFunctionBlocks");

}
getHelperVars();
check();
updatePrevious();
updateFunctionValidation();
```