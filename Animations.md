## Define Global Animations
Each animation is defined globally in a JSON file.
* ### Attributes
* * **FileLocation** [string] : Location of the file that is used for the defined animation
* * **FileType** [string] : Type of file that is being used for the animation
* * * Constrants : Options of "SpriteSheet" and "TextureFolder"
* * **Animations**
* * * **Name** [string] : Name of the animation, used to identify the animation in the Animation Component
* * * **FrameCount** [int] : The amount of animation frames in the animation
* * * **SpriteSize** [int[]] : The width and height of the sprite ([width, height])
* * * * Constrants : **FileType** must be set to "SpriteSheet"
* * * **SpriteStartSite** [int[]] : Location of the inital animation frame ([X, Y])
* * * * Constrants : **FileType** must be set to "SpriteSheet"