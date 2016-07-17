# Notes on common HB class components

## Fields of HB

* hb.store
* hb.ac
* hb.pl
* hb.clock
* hb.masterGainEnv
* hb.clockInterval
* hb.sensors
* hb.share
* hb.rng
* hb.controller
* hb.broadcast
* hb.synch

## Memory storage, persistence and dynamic loading

HB has a general purpose place to store objects that you may want to receive. This is called “store” and can be accessed as hb.store. It is a Hashtable of Objects indexed by Strings. e.g., hb.store.put(“noise”, new Noise(hb.ac));

The sound() and pattern() functions automatically return a generated name of the form snd1,snd2,pattern3,snd4,pattern5 etc. if you want to use these to store sounds or patterns.

reset: causes the clearing of the memory store, connected audio objects (inputs and dependents of hb.ac and hb.pl), all sensor listeners, all clock listeners, and all network listeners.

resetSounding: is the same as reset except all sounding objects (inputs of hb.ac and hb.pl) are kept alive.
clearSound: removes all sounding objects (inputs of hb.ac, and hb.pl), but not dependents.

## Network communication

hb.controller is used to send/receive OSC messages to/from the Controller.
hb.broadcast is used to send/receive OSC messages to/from all other agents.

## Synch


## Sensors


## Audio


## Patterns




