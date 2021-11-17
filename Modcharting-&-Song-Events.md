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
The modchart

### mc_init()
Put your modchart variables after "// modchart vars".

# Song Events

### ct
Points camera toward girlfriend, used for dual part and at the beginning of the song.

### cr
Points camera