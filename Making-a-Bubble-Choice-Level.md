## Creating the Child Levels

Child bubble choice levels are the same as any other level, but they need the Bubble Choice section of the level editor filled in:

![image](https://user-images.githubusercontent.com/68714964/159543719-8415bf17-4c81-4255-8c56-8f5efe01bb78.png)

**Display Name:** What appears for students to click on

**Level description:** Short description of the level

**Optional Thumbnail URL:** Thumbnail for the level. Usually this is a preview of the completed level or a short gif animation of the completed level. The thumbnail displays in a square dimension - keep this in mind with App Lab thumbnails, since the App Lab screen is a rectangle and not a square

## Creating the Parent levels

It's usually easier to clone an existing level. [Here's an example parent level to clone](https://levelbuilder-studio.code.org/levels/25048/)

One you clone the level, you can edit the properties of the level via text:
![image](https://user-images.githubusercontent.com/68714964/159544150-d4341d1a-9880-45e1-a6f7-9a54d8d55c78.png)

**name:** Don't edit this - it's the name of the level itself

**display_name:** The header that appears for the user in the parent level

**description:** Text that appears at the top of the levels

**level:** The exact level name that should appear as a sublevel

Notice that filling in values uses single quotes. If you need to use a contraction when writing a description of display name, you can escape it with `\'`. For example: `display_name: 'That\'s all folks!'`