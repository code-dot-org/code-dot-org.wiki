# Navigating the Blockly Workspace Editors

Blockly levels have several different UI editors that can be accessed via the Admin Box. These let you change the setup for the solution, toolbox, start, recommended, required, and initialization blocks.

## How To Use the Editors

The UI for these editors uses the same drag-and-drop workspace as the levels, so you&#39;ll create all of your edits in the workspace. In order to save your changes in these editors, click the run button. You should see a pop-up that says &quot;You successfully saved the blocks!&quot;

Alternatively, you can change the XML of these blocks directly in the general level editor.

**Note:** You must have levelbuilder privileges to access these options.

### Solution Blocks Editor

**URIs To Know:**

**Access the Solution:**

 /levels/{level ID}/solution=true?

**Edit the Solution:**

/levels/{level ID}/edit\_blocks/solution\_blocks



This editor changes the teacher facing solution. The user&#39;s code itself will not actually be validated against this.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

### Start Blocks Editor

**URIs To Know:**

**Edit the Start Blocks:**

/levels/{level ID}/edit\_blocks/start\_blocks

This editor changes what starter code, or start blocks, show up in the level.

To modify how a start block behaves, right click on the block when it&#39;s in the workspace to see a dropdown of modifications for this block&#39;s behavior.

### Block Modifier Options:

**Duplicate** :

Makes a copy of the block.

**Disable block:**

Disables the block&#39;s functions/ability. Feedback from users on older puzzles that used this feature indicated it was very confusing. ([Example](https://studio.code.org/s/20-hour/stage/11/puzzle/7)) This feature is rarely used now.

**Delete block** :

Deletes the block.

**Make invisible to users** :

Hides the block from the users view. Helpful for having a function run in the background.

**Make undeletable to users** :

Keeps users from being able to delete block from the workspace.

**Make immovable to users** :

Keeps users from dragging this block. This is particularly useful for keeping students from being able to move the `when run` block from the workspace.

**Disable next connection:**

Removes the connecting area at the bottom of a block.

**Make uneditable** :

Makes blocks uneditable. This affects any block where the user could change any aspect of it, like setting the dropdown to a different option or changing what&#39;s inside a function or behavior.

**Lock to parent block:**

Locks the block to the block above it that it&#39;s attached to, also known as the parent. This keeps users from being able to drag or separate it from its parent.

**Set limit:**

Sets a limit on how many times this block can be used

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

### Toolbox Blocks Editor

**URIs To Know:**

**Edit the Toolbox:**

/levels/{level ID}/edit\_blocks/toolbox\_blocks

This editor changes the blocks that are in the toolbox.

By default, if you just drag the blocks out into the workspace and save, they&#39;ll all collect in the toolbox under the general &quot;Blocks&quot; category.

To partition blocks under certain categories, you&#39;ll need to use the Category block.

Give the Category block a name, and then line every block you want under that category underneath the block, like in this example: 
> ![image](https://user-images.githubusercontent.com/14324873/45508594-11450900-b74a-11e8-9f7b-29704f856c4c.png)



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

### Required Blocks Editor

**URIs To Know:**

**Edit the Solution:**

/levels/{level ID}/edit\_blocks/required\_blocks

Required blocks are blocks that must be included in the user&#39;s solution for it to be valid. Use this editor to add any blocks that the user&#39;s solution should be validated for or include. This is a last-resort feature for validation, because it is preferable to design puzzles so that they can&#39;t be perfected without the blocks we want, rather than displaying a &quot;you must use this block&quot; message.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

### Recommended Blocks Editor

**URIs To Know:**

**Edit the Solution:**

/levels/{level ID}/edit\_blocks/recommended\_blocks

Recommended blocks are preferred for solutions, but not required. If recommended blocks are added in this editor, the user&#39;s solution won&#39;t be validated against these blocks. However, if these blocks are missing from their solution, a hint will come up suggesting that the user use the recommended blocks.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

### Initialization Blocks Editor

**URIs To Know:**

**Edit the Solution:**

/levels/{level ID}/edit\_blocks/initialization\_blocks

Initialization blocks are code that runs before the users, but is invisible to the user. This is useful for when you want to set the stage for a level, but don&#39;t want users to be able to see the code. This eliminates the problems associated with setting a block to invisible, such as the blocks getting set out of order.