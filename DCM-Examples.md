## Value Device with Accessors

```java
    public static void main(String[] args) throws InterruptedException {

        // Create an event bus to tie our nodes together
        DeviceEventBus bus = new IDeviceEventBus();

        // Create a simple value device which stores a single value with a
        // getter and setter. Set the value to "Hello"
        Values device = new IValueDevice("id", bus);
        device.setValue("Hello");

        // Create an accessor for this device, and send a SET message with the
        // payload "World"
        DeviceAccessor<String> accessor = new IDeviceAccessor<>("id-accessor", "id", bus);
        accessor.sendValueSet("World");

        // Messages are delivered asynchronously
        Thread.sleep(500);

        System.out.println(device.getValue()); // "World"
    }
```