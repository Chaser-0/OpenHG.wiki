1. Go to [src/Enums/DeviceType.ts](https://github.com/CryZo/OpenHG/blob/master/src/Enums/DeviceType.ts) and add your device type.
2. Create an interface in [src/interfaces](https://github.com/CryZo/OpenHG/tree/master/src/interfaces). **Make sure to extend at least IDevice!** It's often a good idea to extend IToggleDevice because it already includes TurnOn() and TurnOff() methods. Have a look on [src/interfaces/IRGBDevice.ts](https://github.com/CryZo/OpenHG/blob/master/src/interfaces/IRGBDevice.ts) as example.
3. [src/RestApi.ts](https://github.com/CryZo/OpenHG/blob/master/src/RestApi.ts):
   - Add your device structure to the switch in `generateDeviceStructure()`.
   - Add your handler to the switch in the `this.app.get('/controll/:dev/:status', ...)` block in `Run()` method.
4. Add a proxy for your device methods to [src/Room.ts](https://github.com/CryZo/OpenHG/blob/master/src/Room.ts)