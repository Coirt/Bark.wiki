Hey you, Welcome to the Bark wiki.

# Trim LFO
Trim LFO is based on the Fundamental LFO and adds the functionality of offsets to Trim/Limit the top and bottom of the LFO. Extremely useful for Filter sweeps and sequences. Example routing below. I want to add the Logic module code to Trim LFO just have to figure out how to code it. eventually there will be no need to use Quad logic to trim but for now this is how you could route to trim.

Source you want to trim to A1 or B1, Offset_1 to B1/A1 (which ever available), Min to B2/A2, Offset_2 to B2/A2 (whatever available), Max to destination.

![](https://github.com/Coirt/Bark/blob/master/image/Trimming%20an%20LFO.gif?raw=true)

As long as you use the max value and min value in the routing it should work: min.min/max.max will not do much. Swapping Min for Max and vice versa on the A1 + A2 parts will invert the signal you need a min value and a max value for a valid signal. (min to max = +, max to min = -)

You can also use the max/min like so Splitting up  + and - sides.
Just be aware if you change to the max output the signal is now inverted so you will have to adjust the Offset_1 to minus.

![](https://github.com/Coirt/Bark/blob/master/image/SplitLFO.gif)

# Gain

Simple gain knob crank it up. The red dot in the centre is about 10v give or take each maker is roughly 1v goes up to 20v anything after 13 or so will likely start to clip. Some samples you buy in packs are normalised others are -12dB some samples might be recorded at low volumes gain will help with those. It is by far the loudest module I own! 

The volume is linear I am working on making it logarithmic. Updates to follow.

# Quad Logic

Based on Audible Instruments Utilities a.k.a Kinks makes more sense to have 4.


----------
If you have any further curiosities or issues please don't hesitate to ask. 