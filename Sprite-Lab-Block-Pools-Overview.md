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