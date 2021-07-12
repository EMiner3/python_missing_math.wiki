# What does the LFO do?

An LFO generates a wave. 

## Arguments:

* parent - could be anything
* wave - 'triangle' or 'square' or 'saw'
* attenuation - multiplies output
* min - bottom value of wave
* max - top value of wave
* cycletime - crude implementation of frequency
## Use:

Call `run()` to advance to next frame of wave, typically in a pygame while loop.
This will return the value for this frame, which can be assigned to control anything.
***

Making an Instance of LFO follows the format  


`lfo = missing_math.lfo(parent,wave,attenuation,min,max,cycletime)`
***
In practice, this may work like this:  

`lfo_1 = missing_math.lfo(None,'triangle',0.5,0,127,2)`  

Then in your while loop, advance the wave with this:  

`var = lfo_1.run()`

