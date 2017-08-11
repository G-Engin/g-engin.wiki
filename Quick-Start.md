# Introduction
Before starting to create your games you need to know the basic structure that is used in the development of any type of game with G-Engin.

So [download](https://github.com/G-Engin/g-engin/releases) it and let's go!

# Project Folder Structure
This is the basic folder structure for your project.

![Basic Folder Structure](https://raw.githubusercontent.com/G-Engin/g-engin/g-engine/Wiki/BasicStructureFolders.PNG)

# Basic Game Structure
The basic game structure consists of 5 actions:
1. Include reference for GEngin.au3
> ```autoit
> #include "GEngin.au3"
> ```

2. Create global variables for the game screen size
> ```autoit
> Global $scrW = 800, $scrH = 600
> ```

3. Call the function **_GEng_Start** and setting the parameters of ***Title*** and Size ***Width*** and ***Height***
> ```autoit
> _GEng_Start("MyGame", $scrW, $scrH)
> ```

4. Main loop for the game.
    * The function **_GEng_ScrFlush** flush the screen with a background color.
    * The function **_GEng_ScrUpdate** validate all the drawings (Sprites, Text) and update the screen.
    * The condition **GuiGetMsg() = $GUI_EVENT_CLOSE** verify that the Exit button was clicked or ESC was pressed.

Among these functions you should write your code.

> ```autoit
> Do
>     _GEng_ScrFlush($GEng_Color_White)	
>     ; ---
> 
>         ; your code
> 
>     ; ---
>     _GEng_ScrUpdate()
> Until GuiGetMsg() = $GUI_EVENT_CLOSE
> ```

5. Stops G-Engin, deletes the display window, and free all the resources.
> ```autoit
> _GEng_Shutdown()
> ```

# Complete Code
```autoit
#include "GEngin.au3"

Global $scrW = 800, $scrH = 600

_GEng_Start("MyGame", $scrW, $scrH)

Do
    _GEng_ScrFlush($GEng_Color_White)	
    ;~ ---

        ;~ your code

    ;~ ---
    _GEng_ScrUpdate()
Until GuiGetMsg() = $GUI_EVENT_CLOSE 

_GEng_Shutdown()
```

# **[Next >](#TODO)**