# Creating a Callout

A callout is a pop-up that points to a specific area on the screen. These are used to point things out to the user, which might otherwise be difficult to explain just with text.

Callouts can be triggered by events, or when the level loads. They can be used anywhere there&#39;s a reliable CSS reference, but there&#39;s typically two different places where callouts occur: on blocks in the toolbox, and code in the workspace.

## Callouts for Blocks in the Toolbox
![image](https://user-images.githubusercontent.com/14324873/45654918-9e61c800-ba92-11e8-9990-b8ac613549a5.png) 

***


1) Find the ID of the element you want to attach your callout to. You&#39;ll need this later.

You can find this by opening up your browser&#39;s developer console and inspecting the target block. This 
should bring up the html for that block, including its ID, like in the gif below:

> ![image](https://user-images.githubusercontent.com/14324873/45654951-b8030f80-ba92-11e8-86ca-2a0cfaa129f3.png)


2. In the level editor, click on the &quot;Add a callout&quot; button.

> ![image](https://user-images.githubusercontent.com/14324873/45654518-c94b1c80-ba90-11e8-91ea-cab956757904.png)

A form like this should popup:

> ![image](https://user-images.githubusercontent.com/14324873/45654766-f6e49580-ba91-11e8-9d9f-77f36068dd09.png)

3. Fill out the fields you&#39;ll need. This can be confusing at first, here&#39;s what everything does:


  - **ElementID:** This is the ID for the block itself in the following format (replace the stuff in red):

    ![image](https://user-images.githubusercontent.com/14324873/45656124-88570600-ba98-11e8-82f3-60b42cbe3e0f.png)


  - **Localization Key:** Provide a unique value here. These keys are used for reference when the callout is being translated. If you reuse a key then it would reference the original translation.


  - **Callout text:** This is the text you want to appear in the callout.


  - **Qtip on Callout:** Dropdown with options that refer to where the tip of the callout should be positioned (e.g. &quot;top left&quot; would put the tip on the top left of the callout)


  - **Qtip Points to:** Refers to the position of the element the callout should point to (e.g. &quot;bottom right&quot; would make the callout point to the bottom right of the block)


  - **Show When:** Put the name of the link you&#39;d want to use for trigger the callout here. It can be whatever you want it to be.  You&#39;ll reference it later in the instructions.


  - **X and Y Dist:** Use these textboxes to move the callout by different pixel values.


  - **Classes** : These are CSS classes that style the tooltip. The main one used is no-tip, which gets rid of the qtip.


  - **Reappear:** Checking this box allows the callout to appear again when a user clicks on the link in the instructions.


  - **Palette Category:** The name of the palette category you want this callout to appear in.

You&#39;ll see a JSON output when you finish filling these fields in. Don&#39;t worry about that, you don&#39;t have to touch it.

Here&#39;s a completed callout form for blocks in the workspace:


![image](https://user-images.githubusercontent.com/14324873/45654782-0b289280-ba92-11e8-8693-17f973e13987.png)

4. Update the markdown instructions to include a link that triggers the callout. Format (replace the stuff in red):

![image](https://user-images.githubusercontent.com/14324873/45656296-893c6780-ba99-11e8-9789-43baec006301.png)

5. Be **sure** to test your changes!

Congrats, you&#39;ve created a callout for blocks in the toolbox!

***


## Callouts for Code in the Workspace


![image](https://user-images.githubusercontent.com/14324873/45655553-b8e97080-ba95-11e8-9b7b-5bfbbc7b1ef7.png)


1. In the level editor, click on the &quot;Add a callout&quot; button.

![image](https://user-images.githubusercontent.com/14324873/45654518-c94b1c80-ba90-11e8-91ea-cab956757904.png)

A form like this should popup:
> ![image](https://user-images.githubusercontent.com/14324873/45654766-f6e49580-ba91-11e8-9d9f-77f36068dd09.png) 

2. Fill out the fields you&#39;ll need. This can be confusing at first, here&#39;s what everything does:

- **ElementID:** This is the ID for the block itself in the following format (replace the stuff in red):

> ![image](https://user-images.githubusercontent.com/14324873/45656425-4333d380-ba9a-11e8-9140-9638cdac634c.png)


- **Localization Key:** Provide a unique value here. These keys are used for reference when the callout is being translated. If you reuse a key then it would reference the original translation.

- **Callout text:** This is the text you want to appear in the callout.

- **Qtip on Callout:** Dropdown with options that refer to where the tip of the callout should be positioned (e.g. &quot;top left&quot; would put the tip on the top left of the callout)

- **Qtip Points to:** Refers to the position of the element the callout should point to (e.g. &quot;bottom right&quot; would make the callout point to the bottom right of the block)

- **Show When:** Put the name of the link you&#39;d want to use for trigger the callout here. It can be whatever you want it to be.  You&#39;ll reference it later in the instructions.

- **X and Y Dist:** Use these textboxes to move the callout by different pixel values.

- **Classes** : These are CSS classes that style the tooltip. The main one used is no-tip, which gets rid of the qtip.

- **Reappear:** Checking this box allows the callout to appear again when a user clicks on the link in the instructions.

- **Palette Category:** The name of the palette category you want this callout to appear in.

3. Update the callout json below the form to reference the line of code you want the callout to point to.
  - Add a name/value pair inside the &quot;codeStudio&quot; object where the name is &quot;codeString&quot; and the value is the string you want the callout to point to.
  - Example:

![image](https://user-images.githubusercontent.com/14324873/45654822-3c08c780-ba92-11e8-8e86-c79a3a8b242f.png)

4. Update the markdown instructions to include a link that triggers the callout. Format (replace the stuff in red):

![image](https://user-images.githubusercontent.com/14324873/45656503-bb9a9480-ba9a-11e8-88bb-8c48f682dc9e.png)


5. Be sure to test your changes!

Congrats, you&#39;ve created a callout that points to code in the workspace!