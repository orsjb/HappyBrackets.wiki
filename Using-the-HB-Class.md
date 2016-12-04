# Notes on common HB class components #

Note: All Javadocs for HappyBrackets are available online [here](http://www.happybrackets.net/doc/).

## Fields of HB ##

* `hb.share`: a hashtable that can be use to store persistent object.
* `hb.ac`: the AudioContext.
* `hb.pl`: the PolyLimit object to limit polyphony, used with the hb.sound() method.
* `hb.clock`: a master Clock object.
* `hb.masterGainEnv`: an Envelope for controlling the master Gain.
* `hb.clockInterval`: an Envelope for controlling the master Clock interval.
* `hb.sensors`: a class that manages all sensor interaction.
* `hb.rng`: a Java Random class, used for random number generation.
* `hb.controller`: used for communication with the Controller.
* `hb.broadcast`: used for broadcasting.
* `hb.synch`: used for synchronization.

## Memory storage, persistence and dynamic loading

HB has a general purpose place to store objects that you may want to receive. This is called “share” and can be accessed as hb.share. It is a Hashtable of Objects indexed by Strings. e.g., `hb.share.put(“noise”, new Noise(hb.ac));`

The `sound()` and `pattern()` functions automatically return a generated name of the form snd1,snd2,pattern3,snd4,pattern5 etc. if you want to use these to store sounds or patterns.

`reset`: causes the clearing of the memory store, connected audio objects (inputs and dependents of `hb.ac` and `hb.pl`), all sensor listeners, all clock listeners, and all network listeners.

`resetSounding`: is the same as reset except all sounding objects (inputs of `hb.ac` and `hb.pl`) are kept alive.
clearSound: removes all sounding objects (inputs of `hb.ac`, and `hb.pl`), but not dependents.

## Network communication

`hb.controller` is used to send/receive OSC messages to/from the Controller.
`hb.broadcast` is used to send/receive OSC messages to/from all other agents.

## Synch


## Sensors


## Audio


## Patterns




