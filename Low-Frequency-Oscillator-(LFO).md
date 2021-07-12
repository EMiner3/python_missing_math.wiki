# What does the LFO do?

wibble wobble

## Arguments:

parent - could be anything
wave - 'triangle' or 'square' or 'saw'
attenuation - multiplies output
min - bottom value of wave
max - top value of wave
cycletime - crude implementation of frequency
## Use:

call run() to advance to next frame of wave, typically in a pygame while loop
this will return the value for this frame, which can be assigned to control anything
