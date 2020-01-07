# Customizing Droplet Toolbox

The standard toolbox which is generated when you create a new level will set up the blocks in the right categories with the standard parameters. However sometimes you want to specify specific parameters or move blocks to different categories. This goes over how to further customize the droplet toolbox.

For reference blocks normally show up like this in the toolbox
```
{
  "blockName": null
}
```

## Setting the category of a block

To set the category of a block you need to specify the category you want it in:
```
{
  "blockName": {
    "category": "categoryName"
  }
}
```

For example in Gamelab you could move stopSound to the World Category:

```
{
  "stopSound": {
    "category": "World"
  }
}
```

Another use of this is if you want to all a bunch of blocks of different categories all show up together with no categories. Then for every block you would leave the category name blank. [Example Level](https://levelbuilder-studio.code.org/levels/4530).


