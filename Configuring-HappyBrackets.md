#Configuring HappyBrackets#
*AKA making your brackets smile*

HappyBrackets does it's best to have sensible defaults for much of it's configuration. Some days though these defaults may not be quite right. Fear not for you can change them with configuration files :)

To change the configuration of HappyBrackets simply add your configuration file to the directory ```config``` in the HappyBrackets directory (HappyBrackets/config from the root of the git repo).
If you look in this directory you should find some files already present:
```
controller-config.json.default
device-config.json.default
known_devices
```

We can ignore ```known_devices```, the two files we are interested in are ```controller-config.json.default``` and ```device-config.json.default```. **Do not change these!**
Instead create a new file named ```controller-config.json``` or ```device-config.json``` these new files will automatically be used if they exist.

## Devices and device configuration ##
A HappyBrackets device will use the device configuration from the HappyBrackets controller. When a device connects to a controller it requests the controllers device configuration file. The Controller happily furnishes the device with it's configuration file so everyone can be configured the same way :)

## Editing your configuration files ##
As you may have guessed from the file extension HappyBrackets employs the common JSON format for it's configuration files.
HappyBrackets may have trouble starting if there are syntax errors in your JSON, so use a JSON editing plugin in your IDE to edit these (Intellij should prompt you to install this the first time you open a .json file). If you are doing this outside of an IDE you can copy and paste the JSON into an online JSON linting tool to make sure there aren't any errors.

## A note on syntax ##
In the examples below you may notice that some values are quoted and some are not. JSON infers the types of parameters by their formatting so how you write it is important!

If the parameter is quoted this means it is a string like so:
```json
{
  "compositionsPath": "compositions"
}
```

If the parameter is a boolean type it must be either ```true``` or ```false```:
```json
{
  "useHostname":      true
}
```

If the parameter is of a numeric type, such as an integer or a rational value it should be a number and without quotes:
```json
{
  "polyLimit":   4,
  "pi":          3.14159265359
}
```

In the examples below the types used in the JSON are the types which HappyBrackets will accept. If you imply the wrong type in your config file you may prevent HappyBrackets from accepting the configuration file and subsequently prevent the application from starting.
If you would like more information on the JSON format there exists a wealth o tutorials and other references, to begin with you might try: [W3C JSON tutorial] (http://www.w3schools.com/json/)

## Common parameters ##
In Happybrackets there are a number of properties which are shared in both devices and the controller. These parameters are often not stated in config files because they all default back to ```net.happybrackets.config.EnvironmentConfig.java```.
The common parameters and their defaults are:
```json
{
  "multicastAddr":            "225.2.2.5",
  "broadcastPort":            2222,
  "statusFromDevicePort":     2223,
  "clockSynchPort":           2224,
  "codeToDevicePort":         2225,
  "controlToDevicePort":      2226,
  "controllerDiscoveryPort":  2227,
  "controllerHTTPPort":       2228,
  "aliveInterval":            1000
}
```
These common parameters are configurable but they must be matching in both your device and controller configuration files.

## Device Configuration ##
```json
{
    "useHostname": true,
    "polyLimit":   4
}
```
* ```useHostname``` if ```true``` the device will broadcast a nice name to the controller. For compatibility with non-zeroconf enabled systems you can disable this option by setting it to ```false```. If it is false the device will identify itself with an IPv4 address to the controller.

* ```polyLimit``` controls the maximum number of sounds which may be generated at any given time. This option provides a mechanism for controlling the the performance impact of a composition, ensuring a glitch free playback.

## Controller Configuration ##
```json
{
  "useHostname":      true,
  "compositionsPath": "compositions",
  "configDir":        "config",
  "workingDir":       "."
}
```

* ```useHostname``` if ```true``` the controller will broadcast a nice name to the device. For compatibility with non-zeroconf enabled systems you can disable this option by setting it to ```false```. If it is false the device will identify itself with an IPv4 address to the controller.

* ``` compositionsPath``` The path to your compositions directory
* ``` configDir``` The path to you config directory
* ``` workingDir``` the path to your HappyBrackets project directory