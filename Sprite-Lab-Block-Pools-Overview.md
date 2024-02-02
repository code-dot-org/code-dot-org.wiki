# Sprite Lab Block Pools

## Overview

**Key Resource** [List of Sprite Lab Block Pools](https://levelbuilder-studio.code.org/pools)

**Blocks** are the individual Sprite Lab blocks you can use in a level. A **Block Pool** is a collection of Sprite Lab blocks that you can customize and add to levels. The link above shows all the available pools. Clicking on any of the pools will show the list of available blocks.

When editing levels, you can decide to include blocks from different pools in the Block Pool section of the edit page. By default: **every level should include the GamelabJr block pool**. [Click here to view the blocks in that pool](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks)

![image](https://user-images.githubusercontent.com/68714964/201450982-a5b0589b-154b-4680-a1ab-01b07e071a54.png)

Adding a pool to a level doesn't add those blocks to the level by default; it's more like it makes it possible for those blocks to work in that level. If you want to add blocks from that pool to the level, you still need to go through the Toolbox (more on this later).

A good example of a non-standard block custom-created is the Setup Sim block, used in the [Simulating Experiments lesson](https://studio.code.org/s/coursef-2022/lessons/12/levels/2)

![image](https://user-images.githubusercontent.com/68714964/201451342-8ba74e1c-e462-4a74-8b4f-ae8416c7fe17.png)

A good example of a non-standard Block Pool is the [Outbreak Block Pool](https://levelbuilder-studio.code.org/pools/Outbreak/blocks). These blocks were specially designed for prototyping the [Outbreak Simulator activity](https://studio.code.org/s/outbreak), but are no longer used.

## Creating A New Block Pool

This behavior I'm about to describe is truly the dumbest thing I've encountered in our Code.org tools.

1) Go to an existing Block Pool - it doesn't matter which one. You should be a URL that looks like `https://levelbuilder-studio.code.org/pools/{Block Pool Name}/blocks`. For example: you could go to the [Poetry Block Pool](https://levelbuilder-studio.code.org/pools/Poetry/blocks), which is at the URL https://levelbuilder-studio.code.org/pools/Poetry/blocks
2) In the URL: erase the `{Block Pool Name}` and replace it with the new name you want for your block pool. For example: I would change `https://levelbuilder-studio.code.org/pools/Poetry/blocks` to `https://levelbuilder-studio.code.org/pools/newBlockPool/blocks`

![newBlockPool](https://user-images.githubusercontent.com/68714964/201451780-a4525c19-37cc-463c-b9d5-bdeb5e72c0c4.gif)

3) Press enter. When the screen refreshes, you'll have a new block pool you can add to.

4) Bookmark this page, because the list of block pools at https://levelbuilder-studio.code.org/pools doesn't refresh automatically and only once a new block has been made in this pool.

## Creating a New Block - Overview

Once you have a block pool, you can click the "Create New Block" link at the top of the page

![image](https://user-images.githubusercontent.com/68714964/201452158-f5a084a4-97fc-495e-b9db-03817ee813ca.png)

The screen that loads has several areas of interest. I'll describe them below, but most of the time you won't fill these in from scratch. 99% of the time, you'll copy what you want from an existing block and then tweak it (more on that later):

![image](https://user-images.githubusercontent.com/68714964/201452252-c0be57ca-6200-4e0a-83b4-3a24972c1d71.png)

### 1) Metadata 

These three fields are the metadata about your block. When creating a new block, you only need to update the **Category** field (see below)
- **Pool Name** is set automatically. See the "Move blocks between pools" section of this guide to see a reason you might change it.
- **Category** refers to the category drawer you can find this block when editing a level's toolbox. **99% of the time, you should set this to Experimental**, and it will appear in that section of the Toolbox Edit screen on a level.

![image](https://user-images.githubusercontent.com/68714964/201452396-a03b49df-a24c-4e23-b9bd-8296f7887f04.png)

- **Name** is the name of your block and will get updated automatically in a later section.

### 2) Config JSON 

This is where you describe the format of your block. For example: what inputs does it take? Does it have a dropdown? Does it connect inside other blocks? This block will get filled in a JSON format surrounded by `{}`. **Most of the time, you will copy this from an existing block and tweak**. See the Config Options section below for more details about what can go here.

### 3) Block Preview 

This is where the preview of your block will appear, based on what you setup in the (2) Config section. You don't directly edit anything here - instead, it will update based on the config field. **Mastering the appearance of your block comes from a lot of trial-and-error and looking at other block examples**.

![config-edit](https://user-images.githubusercontent.com/68714964/201452794-20251adc-7dd7-4f15-8fa1-59f2cb38d531.gif)

### 4) Generated Code Preview 

This is the code that will be generated and run within Sprite Lab by the block you're creating. It always calls a function, which matches the `func` property in your config file. This `func` property + the Block Pool automatically determines the name for your block

![image](https://user-images.githubusercontent.com/68714964/201452989-c44be400-b279-4edf-a70f-a23db3d68bb9.png)

As you experiment with the block in the (3) Preview area, you can also see how the arguments for your function will appear. Notice that strings need to have their quotes "escaped" by adding a `\` in front of them. In the example below, you can see that I made a mistake and forgot to "escape" the second `"`, which will cause an error when I try to call my function

![generated-code](https://user-images.githubusercontent.com/68714964/201453169-25bf8269-d749-4e9e-81dd-e195010bf931.gif)

### **But wait - where is that function?** Don't worry, that's what (5) helps with

### 5) Helper Code

![image](https://user-images.githubusercontent.com/68714964/201453342-754e5d4b-de53-437b-b642-ea7678cddc52.png)

This is where you can add extra code that gets imported into your level with this block. Specifically: **This is where you should define the function for your block!**

Most of the time, you will fill your function with existing Sprite Lab commands that you can find when pressing Show Code in a Sprite Lab level:

![showCode](https://user-images.githubusercontent.com/68714964/201453606-f3e7971e-e5e7-42cf-9d24-9ab267585987.gif)

### 6) Saving & Cloning buttons

When you're finished, press the "Create Block" button (if you're editing a block, this will say "Update Block" instead).

There are a few special cases where you'll use the "Clone Block" button (see below), but for the most part you can ignore it.

## Creating a New Block - TLDR Steps

1) Press the "Create New Block" button in the block pool you want to create from
2) Type "Experimental" into the **Category** field
3) In a new tab: find a block with a similar style as the block you want to create (ie: has Sprite inputs, or has a dropdown, or is an event block, or is an inline connector block).
4) Copy-and-paste the `config` of that block to the block you're creating
5) Tweak the config file (or find more blocks to copy from) until the block looks the way you want it to
6) Set the appropriate color based on what the block does (see the Block Colors section below)
7) Set the `func` field to a function name that makes sense to you
8) In the helper code section: define that function
9) Write the behavior you want for the block in the function you just created
10) Press the Save Block button

## Block Color Guidelines

This block makes sprites (or is just a block pointing to sprites) - RED 
![image](https://user-images.githubusercontent.com/68714964/201503650-437824ba-51b6-4fec-b9ee-45960d918136.png)


```javascript
  "color": [
    355,
    ".7",
    ".7"
  ]
```

This block does stuff to existing sprites - TEAL 
![image](https://user-images.githubusercontent.com/68714964/201503601-545eea91-cbb7-46e6-9daa-b2f83042912b.png)


```javascript
  "color": [
    184,
    1,
    0.74
  ]
```

literal location objects - YELLOW  
![image](https://user-images.githubusercontent.com/68714964/201503641-fd3ed791-83cb-4e64-a14c-0729fa7677c2.png)

- (this seems to get set automatically when you tell Game Lab the block is a location)

event block but not `when run` - DARK GREEN 
![image](https://user-images.githubusercontent.com/68714964/201503613-670ab315-3431-44a1-a39b-24656da6473a.png)


```javascript
  "color": [
    140,
    1,
    0.74
  ]
```

Behaviors - LIGHT GREEN 
![image](https://user-images.githubusercontent.com/68714964/201503620-86bf2774-5bd4-460f-a03b-fc280fa10191.png)


```javascript
  "color": [
    136,
    ".84",
    ".80"
  ]
```

loops - PINK 
![image](https://user-images.githubusercontent.com/68714964/201503679-0569a101-cd86-4884-b6c5-8a76e55cc675.png)


```javascript
  "color": [
    322,
    0.9,
    0.95
  ]
```

Booleans / Conditionals - DARK BLUE 
![image](https://user-images.githubusercontent.com/68714964/201503627-bbf0141c-128f-4133-adb0-62b27447af3e.png)


```javascript
  "color": [
    197,
    0.88,
    0.78
  ]
```

Variables / Numbers - LIGHT PURPLE 
![image](https://user-images.githubusercontent.com/68714964/201503667-abc0fbc3-327b-40b4-871e-3286bfbbe727.png)


```javascript
  "color": [
    312,
    0.32,
    0.62
  ]
```

World blocks not involving sprites - DARK PURPLE 
![image](https://user-images.githubusercontent.com/68714964/201503688-79713629-ff55-4611-a843-f664d39fc1b2.png)


```javascript
  "color": [
    258,
    "0.35",
    "0.62"
  ]
```

`when run` or similar blocks that could replace it - ORANGE

```javascript
  "color": [
    39,
    1,
    0.99
  ]
```

## Block Text & Parameter Options - Overview

When you create a block, you can set the inputs that a user can use when interacting with a block using `{}` notation. Using the Burst block as an example:

![image](https://user-images.githubusercontent.com/68714964/201503911-bfce4842-4d2a-40ba-8736-43946fa6b31e.png)

Creating the text for this block actually looks like this line in the `Config` area:

```javascript
"blockText": "create {EFFECT} effect with {NUM} {ANIMATION_NAME} sprites"
```

Where `{EFFECT}`. `{NUM}`, and `{ANIMATION_NAME}` are variables that are defined in the `args` section of the Config area. When seen as a whole, it looks like this:

![image](https://user-images.githubusercontent.com/68714964/201503902-2c2d4e35-4aa1-4037-a16f-a3d93c1f9abc.png)

It can be tricky to see, but `args` is an _array_ of `{key: value}` objects, where each object describes one of the arguments. Each argument **must** have a `name` key. Additional keys can determine the format of the argument. For example:

```javascript
  {
    "name": "NUM",
    "type": "Number"
  }
```

The `"type": "Number"` pair tells Sprite Lab to only allow Number or Variable blocks to fit in that slot, resulting in this puzzle-piece slot:

![image](https://user-images.githubusercontent.com/68714964/201504050-856155e7-27f9-4c93-8226-499fa1edaee7.png)

Similarly, the `"customInput": "costumePicker"` pair for "ANIMATION_NAME" tells Sprite Lab to generate a sprite costume picker:

![image](https://user-images.githubusercontent.com/68714964/201504080-36b01599-b6cd-497c-bb9a-c27f52d68121.png)

**You're Not Crazy: There's No Consistency Here Other Than Having A `name` key**. In this example, it's not like all of them have a `type` key that tells Sprite Lab what kind of input to generate. Instead, it bases this decision off of the other keys provided. For example: Providing an `options` key means Sprite Lab will generate a dropdown menu.

Because of this: the best way to figure out what kind of inputs you want is to look at existing blocks and copy what they do.

## Block Text & Parameter Options - TLDR Steps

1) Find an existing block with parameters like the one you want to use in your block, and copy-and-paste the corresponding `args` element into your block.

**Number Block:** 
![image](https://user-images.githubusercontent.com/68714964/201504223-dca6818b-9dd6-4e8b-993b-1f7956f44096.png)

```javascript
  {
    "name": "VAL",
    "type": "Number"
  }
```

- [Burst Block](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_makeBurst/edit)
- [Location At](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_locationAt/edit)
- [Sprite Say Time](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_spriteSayTime/edit)

**Text Block:** 
![image](https://user-images.githubusercontent.com/68714964/201504665-0a8524dd-af48-499a-989b-8adae8ee73eb.png)

```javascript
    {
      "name": "QUESTION",
      "type": "String"
    }
```

- [Set Prompt](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_setPrompt/edit)
- [Prompt With Choices](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_setPromptWithChoices/edit)
- [Sprite Say Time](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_spriteSayTime/edit)


**Type Your Own Number:** 
![image](https://user-images.githubusercontent.com/68714964/201504200-69b772e9-92dc-4fae-a521-e0dd0550c3e6.png)

```javascript
    {
      "name": "DISTANCE",
      "type": "Number",
      "field": true
    }
```

- [Burst Block](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_makeBurst/edit)
- [Location Modifier](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_locationModifier/edit)
- [Setup Sim Block](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_setupSim/edit)

**Type Your Own Text:** 
![image](https://user-images.githubusercontent.com/68714964/201504803-e3130223-7c1e-43f9-b105-070050b9bb13.png)

```javascript
    {
      "name": "SPEECH",
      "type": "String",
      "field": true
    }
```

- [Sprite Say](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_spriteSay/edit)

**Variable Selector Dropdown:** 
![image](https://user-images.githubusercontent.com/68714964/201504317-1a1042b5-3530-418e-8997-87b233bca34a.png)

- [Change Variable By](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_changeVarBy/edit)

```javascript
  {
    "name": "VARIABLE",
    "variableInput": true
  }
```

**Variable Name Picker:** 

```javascript
  {
        "name": "VAR",
        "customInput": "variableNamePicker"
      }
```

**Costume Picker**: 
![image](https://user-images.githubusercontent.com/68714964/201504217-5af1409b-1f2d-4b8f-a5db-22b2a5e2f508.png)

```javascript
    {
      "name": "ANIMATION_NAME",
      "customInput": "costumePicker"
    }
```

- [Burst Block](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_makeBurst/edit)
- [Make New Sprite](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_makeNewSpriteAnon/edit)

**Sprite Input**: 
![image](https://user-images.githubusercontent.com/68714964/201504281-c0363df5-13fc-4b56-91b5-e3ec968a4250.png)

```javascript
  {
    "name": "SPRITE",
    "type": "Sprite"
  }
```

- isCostumeEqual(https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_isCostumeEqual/edit)
- [isTouching](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_isTouchingSprite/edit)

**Dropdown Menu:**

```javascript
    {
      "name": "OPT",
      "options": [
        [
          "follow",
          "\"follow\""
        ],
        [
          "avoid",
          "\"avoid\""
        ]
      ]
    }
```

- [Target Sprite](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_addTarget/edit)
- [Burst Block](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_makeBurst/edit)
- [Location Modifier](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_locationModifier/edit)

**Location:** 
![image](https://user-images.githubusercontent.com/68714964/201504232-8de0f128-df60-4399-90bc-970d9fea28a7.png)

```javascript
    {
      "name": "LOC1",
      "type": "Location"
    }
```

- [Make New Sprite](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_makeNewSpriteAnon/edit)
- [Location Modifier](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_locationModifier/edit)

**Location Picker:**
![image](https://user-images.githubusercontent.com/68714964/201504488-c62cce9d-1ca3-4d8f-8fc2-9c1904620054.png)

```javascript
    {
      "name": "LOCATION",
      "customInput": "locationPicker"
    }
```

- [Location Picker](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_location_picker/edit)

**Behavior:** 
![image](https://user-images.githubusercontent.com/68714964/201504425-46b05df4-0ad6-4b35-b78a-be79ed8daf61.png)

```javascript
    {
      "name": "BEHAVIOR",
      "type": "Behavior"
    }
```

- [Add Behavior](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_addBehaviorSimple/edit)

**Sound Picker:** 
![image](https://user-images.githubusercontent.com/68714964/201504526-c1c7bf51-24a6-45b2-8394-6d228a500eca.png)

```javascript
    {
      "name": "SOUND",
      "customInput": "soundPicker"
    }
```

- [Play Sound Block](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_playSound/edit)

**Colour:** 
![image](https://user-images.githubusercontent.com/68714964/201504578-7c2fcbd5-fc4f-48d5-a471-7abc1fcab3b4.png)

```javascript
    {
      "name": "COLOR",
      "type": "Colour"
    }
```

- [Set Background Color](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_setBackground/edit)

**Background Picker:** 
![image](https://user-images.githubusercontent.com/68714964/201504609-19eac83e-c7e7-4608-8f97-2449724af196.png)

```javascript
    {
      "name": "IMG",
      "customInput": "backgroundPicker"
    }
```

- [Set Background Image As](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_setBackgroundImageAs/edit)

**Add an artificial break in your block text for readability** 
![image](https://user-images.githubusercontent.com/68714964/201504749-efd724f6-d582-4afb-88d3-c4fc6e6e2deb.png)

```javascript
  "blockText": "show title screen {BREAK} title {TITLE} subtitle {SUBTITLE}",
  "args": [
    {
      "name": "BREAK",
      "dummy": true
    }
```

- [Show Title Screen](https://levelbuilder-studio.code.org/pools/GamelabJr/blocks/gamelab_showTitleScreen/edit)

Sidenote: there may be other parameter options [listed here](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/src/blockly/addons/cdoConstants.js)
