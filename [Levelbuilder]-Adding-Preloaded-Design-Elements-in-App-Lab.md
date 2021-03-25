## Adding Preloaded Design Elements to an App Lab Level

1. Create your design elements on the Applab Level you want to add these designs to.

2. While still on this level, open the developers console in your browser.
   - **Chrome/Firefox:** Ctrl + Shift + I, or right click on the page and click Inspect/Inspect Element
   - **Safari:** Options + Cmd + C, or open it from the Menu. If you don’t see it in the menu, open Safari > Preferences, and click on the Advanced Tab. You can add it to the menu here.

3. Type Applab.getHtmlForWidgetMode() into the console and hit enter. You should see an output like this:
![image](https://user-images.githubusercontent.com/8787187/112227079-49b3e080-8bec-11eb-8bb9-495df0763585.png)

4. Copy the output from the console, you'll need this for the next step.
5. Open this level in the level editor and find the box that says "Starting Design Mode HTML"
6. Copy and paste the html from step 4 here and save the level.

Before you celebrate your changes, reset the version history to make sure the design elements were actually loaded.

Now you can celebrate!