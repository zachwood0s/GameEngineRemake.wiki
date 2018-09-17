## How to Create Global Animations
Each animation is defined globally in a JSON file and can be read in through a sprite sheet or a series of textures defined in a common file location.
### Attributes
**FileLocation** `string` : Location of the file that is used for the defined animation

**FileType** `string` : Type of file that is being used for the animation

&nbsp;&nbsp;&nbsp;&nbsp;_Constraints : Options of "SpriteSheet" and "TextureFolder"_

**Animations :** 

&nbsp;&nbsp;&nbsp;&nbsp;**Name** `string` : Name of the animation, used to identify the animation in the Animation Component 

&nbsp;&nbsp;&nbsp;&nbsp;**FrameCount** `int` : The amount of animation frames in the animation

&nbsp;&nbsp;&nbsp;&nbsp;**SpriteSize** `int[]` : The width and height of the sprite `[Width, Height]`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Constrants : **FileType** must be set to "SpriteSheet"_

&nbsp;&nbsp;&nbsp;&nbsp;**SpriteStartSite** _Optional_ `int[]` : Location of the inital animation frame `[X, Y]`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Constraints  : **FileType** must be set to "SpriteSheet"_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Default :_ `[0, 0]`

&nbsp;&nbsp;&nbsp;&nbsp;**FileStartNumber** _Optional_ `int` : Index in the directory of which file to start the animation

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Constraints : **FileType** must be set to "TextureFolder"_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Default :_ `0`

### Scripting

## How to use the Animation Component
The animation component is comprised of a list of animation objects that are defined the Global Animations section. The characteristics about how these animations are implemented are then set throught the Animation Component.
### Attritbutes
**Animations** `List<AnimationObject>` :

&nbsp;&nbsp;&nbsp;&nbsp;**Name** `string` : Name of the animation

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Constraints : must referenced an animation that was defined in Global Animations_

&nbsp;&nbsp;&nbsp;&nbsp;**AnimationTime** _Optional_ `float` : The time it takes for one animation loop to complete

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Default :_ `1.0`

&nbsp;&nbsp;&nbsp;&nbsp;**EventAxis** _Optional_ `string` : The input axis that triggers the animation

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Default :_ `""`

&nbsp;&nbsp;&nbsp;&nbsp;**AxisType** _Optional_ `string` : The type of Input Axis that triggers the event

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Constraints : Options of "Positive" or "Negative" and can only be used if **EventAxis** is used_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Default :_ `"Positive"`

&nbsp;&nbsp;&nbsp;&nbsp;**Loop** _Optional_ `bool` : Run the animation in a loop

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Default :_ `true`

&nbsp;&nbsp;&nbsp;&nbsp;**CompleteAnimation** _Optional_ `bool` : Complete the rest of the animation frames when the animation has ended

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Default :_ `false`

&nbsp;&nbsp;&nbsp;&nbsp;**Override** _Optional_ `bool` : Override previous animation in the current entity

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Default :_ `true`

### Scripting
## Examples
Simple sprite sheet walk animation in JSON
```json
// GlobalAnimations.json
[
  {
    "FileLocation": "WalkSpriteSheet",
    "FileType": "SpriteSheet",
    "Animations": [
      {
        "Name": "walk",
        "FrameCount": 10
      }
    ]
  }
]

// Scene.json

```