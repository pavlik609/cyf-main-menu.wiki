# Introduction
This library was made to be easily used by pepole of diffrent skill levels, (aka quite a selection of presets to use)

## HOW TO REMOVE THE WATERMARK
![chrome_lsTBZEuS2O](https://github.com/pavlik609/cyf-main-menu/assets/63738015/2bfdc6c1-28fe-45c2-b694-272f68861a1a)
If you want to remove the watermark in the corner ( :sad face: ), set
```lua 
USE_WATERMARK = false
```
somewhere in the EncounterStarting function

# Getting started
First, lets get aquainted with the structure of the mod. You can implement your own things using two ways (respectively, cant be mixed) :
## Basics
**FUNCTION OVERRIDE** -
Basic, just redefine a function
```lua
    bg_anim = function() 
        lastCorr.x = ((lastCorr.width*lastCorr.xscale)/1.7)-(corritor_time*2) if corritor_time >= lastCorr.width then corritor_time = 0 else 
        corritor_time = corritor_time +1 end 
        preset_move(credits_panel)   
        preset_move(options_panel) 
        preset_move(main_buttons_panel)    
    end 
```
(bg anim redefined in EncounterStarting)

**FUNCTION AS AN ARGUMENT** - A little bit more complicated, either define a function, or wrap an already existing function in a definition
```lua
        function()  set_button_selection_as_main("options")
                    options_panel["targetX"] = 640-options_panel.width/2
                    main_buttons_panel["targetX"] = 640
        end,
```
(custom function being defined)
```lua
        function()  set_button_selection_as_main("options")
                    options_panel["targetX"] = 640-options_panel.width/2
                    main_buttons_panel["targetX"] = 640
        end,
```
*You need to wrap already existing functions in a wrap*
```lua
function(i) preset_hover_y(i) preset_move(button_table[i]) end,
```
## Your first button
So now lets put that all to play, after we 
```lua
require "main_menu"
```
at the start of EncounterStarting

Syntax :
```lua
    menu_instantiate_button(Number x,Number y,string image,
        function() "on hover" end,

        function(i) "on exit hover" end,

        function(i) "update" end,
        
        function() "on press" end,
    
        string button_selection,
        Sprite parent,
        bool move_before_parent)
```
Now this might seem overwhelming at first, but let's dissect it piece by piece
- x - Self explanitory, x position (depends on move_before_parent if its absx or local x)
- y - Self explanitory
- image - Image path (Note that everyting is in Sprites/MainMenu/*)
- function "on hover" - A function called every frame while being hovered, usefull with the additional bool ["hovFirst"]
- function "on exit hover" - A function called the frame that you are no longer hovering on this button
- function "update" - Called every frame
- function "on press" - Called when you interact

ADD MORE LATER :)