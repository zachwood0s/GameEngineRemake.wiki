## Define Global Animations
Each animation is defined globally in a JSON file.
### Attributes
**FileLocation** <string> : Location of the file that is used for the defined animation

**FileType** `string `: Type of file that is being used for the animation

&nbsp;&nbsp;&nbsp;&nbsp;_Constraints : Options of "SpriteSheet" and "TextureFolder"_

**Animations :** 

&nbsp;&nbsp;&nbsp;&nbsp;**Name** [string] : Name of the animation, used to identify the animation in the Animation Component 

&nbsp;&nbsp;&nbsp;&nbsp;**FrameCount** [int] : The amount of animation frames in the animation

&nbsp;&nbsp;&nbsp;&nbsp;**SpriteSize** [int[]] : The width and height of the sprite ([width, height])

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Constrants : **FileType** must be set to "SpriteSheet"_

&nbsp;&nbsp;&nbsp;&nbsp;**SpriteStartSite** _Optional_ [int[]] : Location of the inital animation frame ([X, Y])

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Constrants : **FileType** must be set to "SpriteSheet"_