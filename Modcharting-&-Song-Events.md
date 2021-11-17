Modcharting in this engine is a little less straight forward than in FNF Kade Engine or FNF PsychEngine, so this will take some time to learn.

Song Events require you to edit the cmd function in tab 7, this is where all of the "triggers" (or Song Events) are located. 

**To add song events, I recommend you use a text editor to create them, I recommend using Notepad++ to chart these events. After you are finished, you have to use [#pnp_compress](https://www.lexaloffle.com/bbs/?pid=95794#p) and paste the triggers into the tr_add() function in init_triggers() in tab 2.**

# How do you create a trigger map?

Basically, these triggers are in a similar layout to notes. It is an array of:
{Position in song (or Note position in the Pico-8 sound editor), Event}

Here's an example of a trigger map:

`
tr_add("0,swap_arrows:24,reset_arrows",0)
`

Each trigger is split by a ":" or colon.

# Modcharts

## Functions

### offsetarrow(ind, x, y)

ind - The arrow index 0-7, 0-3 being the opponents arrows.
x - the x offset
y - the y offset

### oalerp(_ind,_func,_sm,_im,_range,_xy,_lerp)
This is a shorter version of offsetarrow + lerp, but I recommend just using the offsetarrow function.
If you want to make a offsetarrow + lerp func, do it yourself, this function is trash.

### mc_update()
Your modchart script!

### mc_init()
Put your modchart variables after "// modchart vars".

### mc_arrow_color()
You can use this if you want to, but this isn't necessary. You can delete the code inside of the function if you don't want to use it.
It is basically the same thing as arrow_color, I'm not going to explain how this works.

# Song Events

## ct (Center Cam)
Points camera toward girlfriend, used for dual part and at the beginning of the song.

## cr (Right Cam)
Points camera toward boyfriend

## cl (Left Cam)
Points camera toward opponent

## th (Toggle Arrows Hidden)
Shows or hides all arrows

## / (Toggle Arrow Hidden)
Shows or hides one arrow

### Parameters
Value 1: Which arrow to hide or show

# Modchart Variables

srlspd - Arrow scroll speed multiplier

arrowhid - This array contains if the arrows are hidden or not. Example: arrowhid[4]=true (hides bf's left arrow)

arrowoff - Array of arrow offsets

ctls - Explaination coming soon!

camoff - {x,y}

dual - this is optional, this is the VS Immortal dual/trio arrow mode. If set to true, this will be enabled.
