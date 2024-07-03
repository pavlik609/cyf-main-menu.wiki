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

There are some basic presets, that may fit your assignment, but ill cover on how to create them a little bit later in this post

## Miscellaneous initialization 
after requiring, we call ```menu_start()```, (note that after this, SOME things may be able to switched around)
We need to create a bunch of button selections(aka groups)
```lua
create_button_selection("main_buttons")
```
Set one as the main,by the way this can be called at any point
```lua
set_button_selection_as_main("main_buttons")
```
Creates a menu sprite, the advantage is that all menu sprites can now be handeled easily using a single array
```lua
menu_create_sprite(Number x,Number y,string spr,sprite anchor_sprite,string layer,bool mov_before_parent)
```
For further integration, we can make a few variables using
```lua
menu_create_variable(key,default_value)
```
# Menu integration
For quality of life, a basic menu slider has been provided
```lua
menu_create_slider(30.5,175,"Master_Volume",1.00,0,0.01,nil,nil,options_panel,"options","Master volume : ",function() sound_settings_callback() end,nil)
```
The first few are just basic things : x,y, menu variable key, maximum val, minimum val, increment

then override_slider_img and override_knob, used for changing the sprite (honestly you can just change the actuall sprite, use this if you wana have more types)

the button selection, text to show the value, callback for changing the actuall coresponding thing (in the example, the callback contains a bunch of
NewAudio.SetVolume's, can be anything else though)
And a function to change the whole text formatting (aka you can use if statements for like a difficulty slider)
```lua
function(var)
        if var <= 0.25 then
            return "[instant]Low"
        end
        if var == 0.5 then
            return "[instant]Medium"
        end
        if var == 0.75 then
            return "[instant]High"
        end
        if var == 1 then
            return "[instant]Extreme"
        end
    end
```
example

# Conclusion
Thats all, go wild! Personally i woudlnt mind if you tagged me wherever to show your creations,

though this isnt all, the documentation will immensely help you make your own behaviour