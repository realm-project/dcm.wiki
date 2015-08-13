## Value Device with Accessors

This example shows how to create a simple value device, and how to set it

```java
    public static void main(String[] args) throws InterruptedException {


        // Create an event bus to tie our nodes together
        DeviceEventBus bus = new IDeviceEventBus();

        // Create a simple value device which stores a single value with a
        // getter and setter. Set the value to "Hello"
        Value device = new IValueDevice("id", bus);
        device.setValue("Hello");

        // Create an accessor for this device
        DeviceAccessor<String> accessor = new IDeviceAccessor<>("id-accessor", "id", bus);
        Thread.sleep(50);
        // The accessor will query the device automatically on startup
        System.out.println(accessor.getState()); // "Hello"
        // Send a SET message with the payload "World"
        accessor.sendValueSet("World");

        // Messages are delivered asynchronously
        Thread.sleep(50);

        System.out.println(device.getValue()); // "World"
        System.out.println(accessor.getState()); // "World"
    }
```

