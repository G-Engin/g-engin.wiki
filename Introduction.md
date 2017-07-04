# Summary
G-Engin is a simple and complet 2D game developpement UDF for AutoIt3!
It is intended for fast and headache-less game creation, because it takes care for you about all technical aspects of graphics, sounds and physics
G-Engin uses
* For graphics: GDI+
* Sounds: BASS
* Physics: Custom tiny engin of mine

# Basic Structure

```autoit
#include "GEngin.au3"
#include <GUIConstantsEx.au3>

; This is to get mouse position relatively to the window, not to the screen (by default)
Opt("MouseCoordMode", 2)

Global $scrW = 800, $scrH = 600

_GEng_Start("MyGame", $scrW, $scrH)

Do
    _GEng_ScrFlush(0xFFFFFFFF)	
    ; ---

        ; your code

    ; ---
    _GEng_ScrUpdate()
Until GuiGetMsg() = $GUI_EVENT_CLOSE 

_GEng_Shutdown()
```

# Objects
G-Engin is based on some basic objects (really, they are arrays)

# Image
Is a basic texture that can be linked with a **Sprite** object.
You can load several pictures format into an Image Object (bmp, gif, jpg, png, tiff, emf), you can also load only a part (Rectangle) of a picture into an Image Object.  (See __GEng_ImageLoad_)
Finally, you can load a binary string representing a picture file, this is usefull to embeed your ressources in your script without the need to extract them on the hard drive.  (See __GEng_ImageLoadStream_)

# Sprite
(__GEng_Sprite_Create_) is the main object of G-Engin, it is a advanced 2D Sprite with
* A Texture represented by an Image Object of a part (Rectangle) of an Image Object (__GEng_Sprite_ImageSet_ & __GEng_Sprite_ImageSetRect_)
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