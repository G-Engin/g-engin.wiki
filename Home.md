# Summary
G-Engin is a simple and complete AutoIt UDF for 2D game development and is designed to create quick and headache-free games because the management of all technical aspects of graphics, sounds and physics are provided by the UDF.

G-Engin uses
* For graphics: [GDI+](https://www.autoitscript.com/autoit3/docs/libfunctions/GDIPlus%20Graphics%20Management.htm)
* Sounds: [BASS](https://www.autoitscript.com/forum/topic/83481-bass-function-library-sound-and-music-functions)
* Physics: Custom tiny engin of mine

# Objects
G-Engin is based on some basic objects (really, they are arrays)

# Image
Is a basic texture that can be linked with a **Sprite** object.
You can load several pictures format into an Image Object (bmp, gif, jpg, png, tiff, emf), you can also load only a part (Rectangle) of a picture into an Image Object.  **See** [_GEng_ImageLoad](https://github.com/G-Engin/g-engin/blob/g-engine/GEngin/GEng_Image.au3#L33-L76)
Finally, you can load a binary string representing a picture file, this is usefull to embeed your ressources in your script without the need to extract them on the hard drive.  **See** [_GEng_ImageLoadStream](https://github.com/G-Engin/g-engin/blob/g-engine/GEngin/GEng_Image.au3#L78-L166)

# Sprite
[_GEng_Sprite_Create](https://github.com/G-Engin/g-engin/blob/g-engine/GEngin/GEng_Sprite.au3#L53-L85) is the main object of G-Engin, it is a advanced 2D Sprite with
* A Texture represented by an Image Object of a part (Rectangle) of an Image Object [_GEng_Sprite_ImageSet](https://github.com/G-Engin/g-engin/blob/g-engine/GEngin/GEng_Sprite.au3#L87-L154) & [_GEng_Sprite_ImageSetRect](https://github.com/G-Engin/g-engin/blob/g-engine/GEngin/GEng_Sprite.au3#L156-L199)
* Position (__GEng_Sprite_PosSet_), Angle (__GEng_Sprite_AngleSet_), Size (__GEng_Sprite_SizeSet_)
* Velocity (__GEng_Sprite_SpeedSet_), Acceleration (__GEng_Sprite_AccelSet_), Innertia (__GEng_Sprite_InnertieSet_)
* Angular velocity (__GEng_Sprite_AngleSpeedSet_), Angular acceleration (__GEng_Sprite_AngleAccelSet_), Angular innertia (__GEng_sprite_AngleInnertieSet_)
* A Shape that can be Point, Rectangle (AABB) or Circle (__GEng_Sprite_CollisionSet_)
* A Mass (used by dynamic collision calculations) (__GEng_Sprite_MasseSet_)

# Animation
(__GEng_Anim_Create_) is a collection of animation frames (__GEng_Anim_FrameAdd_), and each animation frame have:
* A Texture represented by an Image Object of a part (Rectangle) of an Image Object
* A duration (in ms)

An Animation Object can be applied to a Sprite Object (See __GEng_Sprite_Animate_) to animate it, the frames of the animation object are applied one by one to the sprite.

# Font
Is a font definition (Font name, size, style...) to be used by Text Object to draw text on screen (__GEng_Font_Create_)

# Sound
Represents a sound file (MP3, MP2, MP1, OGG, WAV, AIFF), it hase some basic parameters (volum, pitch, pan)

# Functions
In addition to these object, there are some functions

# System Function
Starting G-Engin systems, opening a render window, geting the FPS...  (System)

# Geometry Functions
Very usefull in 2D games (distances, angles, vectors...)  (Geometry functions)

# **[Quick Start >](Quick-Start)**