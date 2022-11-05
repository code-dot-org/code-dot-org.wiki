**Library Source: [Click Here](https://levelbuilder-studio.code.org/libraries/zValidationHelperFunctions/)**

## Functions

<dl>
<dt><a href="#checkOneSprite">checkOneSprite(spriteIds)</a> ⇒ <code>boolean</code></dt>
<dd><p>Category: HELLO WORLD</p>
<p>Checks if there is at least one sprite.</p>
</dd>
<dt><a href="#minimumSprites">minimumSprites(spriteIds, n)</a> ⇒ <code>boolean</code></dt>
<dd><p>Category: SPRITE LAB</p>
<p>Checks if there are a specified minimum number of sprites.</p>
</dd>
<dt><a href="#checkBackgroundChanged">checkBackgroundChanged()</a> ⇒ <code>boolean</code></dt>
<dd><p>Category: HELLO WORLD LEVEL</p>
<p>Checks if the background was changed.</p>
</dd>
<dt><a href="#checkSpriteLocations">checkSpriteLocations(spriteIds)</a> ⇒ <code>boolean</code></dt>
<dd><p>Category: HELLO WORLD</p>
<p>Checks the locations of all sprites.</p>
</dd>
<dt><a href="#checkSpriteCostumes">checkSpriteCostumes(spriteIds)</a> ⇒ <code>boolean</code></dt>
<dd><p>Category: HELLO WORLD</p>
<p>Checks the costumes of all sprites.</p>
</dd>
<dt><a href="#checkMatchingSpriteCostumes">checkMatchingSpriteCostumes(spriteIds)</a> ⇒ <code>boolean</code></dt>
<dd><p>Category: SPRITE LAB</p>
<p>Checks the costumes of all sprites.</p>
</dd>
<dt><a href="#checkSpritesTouching">checkSpritesTouching(spriteIds)</a> ⇒ <code>boolean</code></dt>
<dd><p>Category: HELLO WORLD</p>
<p>Checks if sprites are touching.</p>
</dd>
<dt><a href="#checkActiveSpeech">checkActiveSpeech(spriteIds)</a> ⇒ <code>boolean</code></dt>
<dd><p>Category: HELLO WORLD LEVEL</p>
<p>Checks if any sprite has active speech.</p>
</dd>
<dt><a href="#checkTwoSprites">checkTwoSprites(spriteIds)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if there are at least two sprites.</p>
</dd>
</dl>

<a name="checkOneSprite"></a>

## checkOneSprite(spriteIds) ⇒ <code>boolean</code>
Category: HELLO WORLD

Checks if there is at least one sprite.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if there is at least
        one sprite and false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| spriteIds | <code>array</code> | array of current active sprites |

<a name="minimumSprites"></a>

## minimumSprites(spriteIds, n) ⇒ <code>boolean</code>
Category: SPRITE LAB

Checks if there are a specified minimum number of sprites.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if there are at least
        n sprites and false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| spriteIds | <code>array</code> | array of current active sprites |
| n | <code>number</code> | number of sprites to check |

<a name="checkBackgroundChanged"></a>

## checkBackgroundChanged() ⇒ <code>boolean</code>
Category: HELLO WORLD LEVEL

Checks if the background was changed.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if the background
        was changed and false otherwise.  
<a name="checkSpriteLocations"></a>

## checkSpriteLocations(spriteIds) ⇒ <code>boolean</code>
Category: HELLO WORLD

Checks the locations of all sprites.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if all sprites have 
        different locations and false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| spriteIds | <code>array</code> | array of current active sprites |

<a name="checkSpriteCostumes"></a>

## checkSpriteCostumes(spriteIds) ⇒ <code>boolean</code>
Category: HELLO WORLD

Checks the costumes of all sprites.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if all sprites have 
        different costumes and false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| spriteIds | <code>array</code> | array of current active sprites |

<a name="checkMatchingSpriteCostumes"></a>

## checkMatchingSpriteCostumes(spriteIds) ⇒ <code>boolean</code>
Category: SPRITE LAB

Checks the costumes of all sprites.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if all sprites have 
        the SAME costume and false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| spriteIds | <code>array</code> | array of current active sprites |

<a name="checkSpritesTouching"></a>

## checkSpritesTouching(spriteIds) ⇒ <code>boolean</code>
Category: HELLO WORLD

Checks if sprites are touching.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if no sprites are
        touching and false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| spriteIds | <code>array</code> | array of current active sprites |

<a name="checkActiveSpeech"></a>

## checkActiveSpeech(spriteIds) ⇒ <code>boolean</code>
Category: HELLO WORLD LEVEL

Checks if any sprite has active speech.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if any sprite has
        active speech and false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| spriteIds | <code>array</code> | array of current active sprites |

<a name="checkTwoSprites"></a>

## checkTwoSprites(spriteIds) ⇒ <code>boolean</code>
Checks if there are at least two sprites.

**Kind**: global function  
**Returns**: <code>boolean</code> - Returns true if there are at least
        two sprites and false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| spriteIds | <code>array</code> | array of current active sprites |

