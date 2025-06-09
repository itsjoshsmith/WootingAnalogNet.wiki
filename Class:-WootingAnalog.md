The WootingAnalog class is the primary interface for interacting with Wooting analog devices. It provides methods for initialization, device management, reading analog values, and setting keycode modes.

Key Methods

•Initialise()
Initializes the SDK and returns the number of connected devices.

•IsInitialised()
Returns true if the SDK is initialized and ready.

•Uninitialise()
Shuts down the SDK and releases resources.

•Dispose()
Disposes of the object and releases unmanaged resources.

•SetKeyCodeMode(EKeyCodeMode mode)
Sets the keycode mode (ScanCode1, HID, VirtualKey).

•ReadAnalog(ushort keyCode)
Reads the analog value (0.0–1.0) for a given key code.

•ReadAnalog(ushort keyCode, ulong deviceId)
Reads the analog value for a specific key on a specific device.

•ReadFullBuffer(ushort[] keyCodes, float[] values, uint bufferSize)
Reads the current analog state for all keys into provided buffers.

•GetConnectedDevicesInfo(out WootingAnalogDeviceInfo[] devices, int maxDevices)
Retrieves information about all connected devices.

•SetDeviceEventCallback(Action<EWootingAnalogDeviceEventType, ref WootingAnalogDeviceInfo> callback)
Registers a callback for device connect/disconnect events.

•ClearDeviceEventCallback()
Unregisters the device event callback.