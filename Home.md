Hey you, Welcome to the Bark wiki.

# Trim LFO
----------

### **Trimming**

Trim LFO is based on the Fundamental LFO's and adds the functionality of Kinks/Utilities Logic section which can Trim/Limit the top and bottom values of the LFO keeping the original wave intact. Extremely useful for Filter sweeps, panning and sequences to name but a few.

![](https://github.com/Coirt/Bark/blob/master/image/Trimming%20an%20LFO.gif?raw=true)

### **Clock**

Any LFO with a Square wave and a pulse width can be used as a clock once the parameters are set correctly. In Rack a clock responds to a pulse between 1v and 2v. On Trim Set the pulse width (PW knob) to -10 and set offset 2 between -1.0 and -0.0 take the Sqr output, in the offset section and connect it to any clock input. The frequency/BPM on the display is your clock. As a rule of thump multiply the frequency display value by 60 to get the BPM: 1.9453889*60 = 116.723bpm 

note - if you invert the signal you will need to change the PW to 10

![](https://github.com/Coirt/Bark/blob/0.6.3/image/Using%20TrimLFO%20as%20a%20clock.gif?raw=true)

----------

#Logic
----------

### **splitting**

You could us Logic in a number of ways one way is to split an LFO signals min/max values.

![](https://github.com/Coirt/Bark/blob/master/image/SplitLFO.gif)
Based on Audible Instruments Utilities a.k.a Kinks, but 4 times as logical.


----------
If you have any further curiosities or issues please don't hesitate to ask. 