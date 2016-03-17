
### The `AGEDevice` class

The heart of the AGE engine lies in the `AGEDevice` class.  
This class takes care of the graphics and scene management of your game.

To begin, create a new device.

`using namespace age;`  
`AGEDevice *device = AGEDevice::New();`  
`if ( device == nullptr ) exit(1);`  

It's a good idea to check if `AGEDevice::New()` returned null in case there was some error while instantiating the device


