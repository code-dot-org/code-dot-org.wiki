# General Validation Template

To be used in individual levels

```javascript
//Make sure [CSC Module Helper Library] is included as a library in this level
if (World.frameCount == 1) {
  //Everything in this if-statement will just run once, during the first frame of your level
  //README() //uncomment this to see the README for the helper library in the console of this level
  //turnOnDebugging() //uncomment this to use a DEBUG global variable to control console.log statements in your code
  
  setFailTime(150); // Frames to wait before failing student
  setDelayTime(90); // Frames to wait after success before stopping program
  setupPrevious(); //Defines the validationProps.previous{} object. To use it, call updatePrevious() at the end of this box
  
  //use addCriteria to setup the validation logic.
  //You can use criterion commands as helper functions: 
  //https://github.com/code-dot-org/code-dot-org/blob/staging/apps/src/p5lab/spritelab/commands/criterionCommands.js
  addCriteria(function() {
    //You can reference global variables from helper library (use the README to remind what those are)
    
    //Add your logic here. For example: iterating through sprites or animations
    //Eventually, you need some kind of if-statement to determine if we passed the criteria
    if(thing_to_test) {
      //If you made it here: we passed the criteria
      return true;
    }
    //If you made it here: we failed the criteria
    if(DEBUG) {
      console.log("Feedback string for testing - delete later");
    }
    return false;
  }, "noSprites");  // include i18n feedback string
}
//Everything after this will run during each 'tick' of the draw loop in your level
//Be careful about putting console.log statements here

//Always have this first to get most up-to-date helper variables
getHelperVars();

//This is what calls updateValidation in 
//https://github.com/code-dot-org/code-dot-org/blob/staging/apps/src/p5lab/spritelab/commands/validationCommands.js
//To check the validation criteria
check();

//Always have this at end to store previous state in validationProps.previous
updatePrevious();
```