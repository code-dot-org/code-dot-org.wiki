# Creating a Callout

A callout is a pop-up that points to a specific area on the screen. These are used to point things out to the user, which might otherwise be difficult to explain just with text.

Callouts can be triggered by events, or when the level loads. They can be used anywhere there's a reliable CSS reference, but there's typically two different places where callouts occur: on blocks in the toolbox, and code in the workspace.

### Note: These instructions work in App Lab and Game Lab - there may be issues with Sprite Lab. [See this Slack thread for more details](https://codedotorg.slack.com/archives/C1B3PNDL7/p1636994378061500)

## Callouts for Blocks in the Toolbox
![image](https://user-images.githubusercontent.com/14324873/45654918-9e61c800-ba92-11e8-9990-b8ac613549a5.png)

***


1) Find the ID of the element you want to attach your callout to. You'll need this later.

You can find this by opening up your browser's developer console and inspecting the target block. This
should bring up the html for that block, including its ID, like in the gif below:

> ![image](https://user-images.githubusercontent.com/14324873/45654951-b8030f80-ba92-11e8-86ca-2a0cfaa129f3.png)


2. In the level editor, click on the "Add a callout" button.

> ![image](https://user-images.githubusercontent.com/14324873/45654518-c94b1c80-ba90-11e8-91ea-cab956757904.png)

A form like this should popup:

> ![image](https://user-images.githubusercontent.com/14324873/45654766-f6e49580-ba91-11e8-9d9f-77f36068dd09.png)

3. Fill out the fields you'll need. This can be confusing at first, here's what everything does:


  - **ElementID:** This is the ID for the block itself in the following format (replace the stuff in red):

    ![image](https://user-images.githubusercontent.com/14324873/45656124-88570600-ba98-11e8-82f3-60b42cbe3e0f.png)


  - **Localization Key:** Provide a unique value here. These keys are used for reference when the callout is being translated. If you reuse a key then it would reference the original translation.


  - **Callout text:** This is the text you want to appear in the callout.


  - **Qtip on Callout:** Dropdown with options that refer to where the tip of the callout should be positioned (e.g. "top left" would put the tip on the top left of the callout)


  - **Qtip Points to:** Refers to the position of the element the callout should point to (e.g. "bottom right" would make the callout point to the bottom right of the block)


  - **Show When:** Put the name of the link you'd want to use for trigger the callout here. It can be whatever you want it to be, but no spaces - use dashes or underscores instead.  You'll reference it later in the instructions.


  - **X and Y Dist:** Use these textboxes to move the callout by different pixel values.


  - **Classes** : These are CSS classes that style the tooltip. The main one used is no-tip, which gets rid of the qtip.


  - **Reappear:** Checking this box allows the callout to appear again when a user clicks on the link in the instructions.


  - **Palette Category:** The name of the palette category you want this callout to appear in.

You'll see a JSON output when you finish filling these fields in. Don't worry about that, you don't have to touch it.

Here's a completed callout form for blocks in the workspace:


![image](https://user-images.githubusercontent.com/14324873/45654782-0b289280-ba92-11e8-8693-17f973e13987.png)

4. Update the markdown instructions to include a link that triggers the callout. Format (replace the stuff in red):

```[<link text>](#triggercallout=<"show when" field>)```

5. Be **sure** to test your changes!

Congrats, you've created a callout for blocks in the toolbox!

***


## Callouts for Code in the Workspace


![image](https://user-images.githubusercontent.com/14324873/45655553-b8e97080-ba95-11e8-9b7b-5bfbbc7b1ef7.png)


1. In the level editor, click on the "Add a callout" button.

![image](https://user-images.githubusercontent.com/14324873/45654518-c94b1c80-ba90-11e8-91ea-cab956757904.png)

A form like this should popup:
> ![image](https://user-images.githubusercontent.com/14324873/45654766-f6e49580-ba91-11e8-9d9f-77f36068dd09.png)

2. Fill out the fields you'll need. This can be confusing at first, here's what everything does:

**Fields that Affect The Callout Itself. These are the most important**

- **ElementID:** _Leave this blank!_ You only use this field when creating a callout on an existing block on the page (like in the toolbox). For callouts in the code, you use a different process

- **Localization Key:** Provide a unique value here. These keys are used for reference when the callout is being translated. If you reuse a key then it would reference the original translation.
  - STANDARDIZATION TIP: [Curriculum] U[Unit #]L[Lesson #].[Level Number] - [The link text that you use in instructions]
  - Example: CSD U3L12.2 - if_statement (and then later, the link to the callout will be #triggercallout=if_statement)

- **Callout text:** This is the text you want to appear in the callout.

- **Show When:** Put the name of the link you'd want to use for trigger the callout here. It can be whatever you want it to be but no spaces - use dashes or underscores instead.  You'll reference it later in the instructions.
  - In the instructions, this will show up as part of the link: `[Show Me Where](#triggercallout={{This_Text_Here}})`

- **Reappear:** Checking this box allows the callout to appear again when a user clicks on the link in the instructions.

**Fields that Affect the Position of the Callout**

- **Qtip on Callout:** Dropdown with options that refer to where the tip of the callout should be positioned (e.g. "top left" would put the tip on the top left of the callout)

- **Qtip Points to:** Refers to the position of the element the callout should point to (e.g. "bottom right" would make the callout point to the bottom right of the block)

- **X and Y Dist:** Use these textboxes to move the callout by different pixel values.

- **Classes** : These are CSS classes that style the tooltip. The main one used is no-tip, which gets rid of the qtip.

- **Palette Category:** The name of the palette category you want this callout to appear in.

3. This next step takes place in the actual code blob that is being automatically generated by the text inputs - you need to manually edit the JSON code to look for the custom text string in the code.

- Find the part of the code that looks like:
```
"codeStudio": {
  //SOME STUFF, like canReappear and dropletPaletteCategory
}
```

- In that SOME STUFF section, add a comma to the end of the previous last line and add new line: `codeString: "{{the literal string of code you want it to find}}"`

This step is tricky - here's a before-and-after of how this change could look (there are also examples at the bottom of the page).

**Before:**
```
"codeStudio": {
    "canReappear": true,
    "dropletPaletteCategory": ""
   },
```

**After:** (notice the extra comma at the end of the 2nd line in "codeStudio" that wasn't there before)
```
   "codeStudio": {
    "canReappear": true,
    "dropletPaletteCategory": "",
     "codeString": "//Add your variable update here"
   },
```

4. Update the markdown instructions to include a link that triggers the callout. Format (replace the stuff in red):

```[<link text>](#triggercallout=<"show when" field>)```

5. Be sure to test your changes!

Congrats, you've created a callout that points to code in the workspace!

## Examples of Completed Callouts

```
[
 {
  "localization_key": "U6L6.4 - Counter",
  "callout_text": "Increase your variable here",
  "element_id": "",
  "on": "increase_variable",
  "qtip_config": {
   "codeStudio": {
    "canReappear": true,
    "dropletPaletteCategory": "",
     "codeString": "//Add your variable update here"
   },
   "style": {
    "classes": ""
   },
   "position": {
    "my": "right center",
    "at": "left center",
    "adjust": {
     "x": 0,
     "y": 0
    }
   }
  }
 },
  {
  "localization_key": "U6L6.4 - If",
  "callout_text": "Add your if-statement here",
  "element_id": "",
  "on": "if-statement",
  "qtip_config": {
   "codeStudio": {
    "canReappear": true,
    "dropletPaletteCategory": "",
     "codeString": "//Add your if-statement here"
   },
   "style": {
    "classes": ""
   },
   "position": {
    "my": "right center",
    "at": "left center",
    "adjust": {
     "x": 0,
     "y": 0
    }
   }
  }
 }
]
```

**Instructions:**

```
# Do This

- Add code inside your event that increases the `size` variable by 10 each time a button is pressed ( [Show me where](#triggercallout=increase_variable) )
- Add an if-statement that checks when the heart has reached a size of at least 300 pixels ( [Show me where](#triggercallout=if-statement) )
- Inside the if-statement: Have the buzzer make a noise to let the user know they're reached their goal
```

## Template for Callouts in Code Area

You still need to press the "Add Callout" button, but then you can copy-and-paste this into the JSON blob and edit it directly

```
[
 {
  "localization_key": "CSD U#L#.LEVEL - {{SAME THING IN 'on' PART OF JSON}}",
  "callout_text": "{{WHAT APPEARS IN THE CALLOUT}}",
  "element_id": "",
  "on": "{{GOES INSIDE LINK - [link](#triggercallout=THISPART)",
  "qtip_config": {
   "codeStudio": {
    "canReappear": true,
    "dropletPaletteCategory": "",
     "codeString": "{{LITERAL CODE STRING TO LOOK FOR IN THE CODE}}"
   },
   "style": {
    "classes": ""
   },
   "position": {
    "my": "right center",
    "at": "left center",
    "adjust": {
     "x": 0,
     "y": 0
    }
   }
  }
 }
]
```