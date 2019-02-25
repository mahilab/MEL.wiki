At the heart of the MEL library is the DAQ framework, which abstracts low level access to various devices into easy-to-use and flexible C++ `Daq` classes. At present, MEL provides interfaces for the following DAQs with plans to integrate more in the near future. 

| DAQ | Header | Operating System(s) | 
|---|---|---|
|Quanser Q8-USB |`<MEL/Daq/Quanser/Q8Usb.hpp>` | Windows | 
|Quanser Q2-USB | `<MEL/Daq/Quanser/Q2Usb.hpp>`| Windows |
|NI myRIO | `<MEL/Daq/NI/MyRio/MyRio.hpp>` | NI Linux Real-Time |

A `Daq` object can created and opened in the following way:

```cpp
MyRio myrio;
if (!myrio.open())
    return 1;  // the device did not open, fail-fast
```

Once a DAQ is open, it can be enabled:

```cpp
myrio.enable()
```

The distinction between `open()` and `enable()` is that `open()` simply initializes communication between the software and hardware drivers, while `enable()` sets the device to its initial state (e.g. setting initial digital or analog outputs to 0 V or some other values).

## Modules

Each `Daq` contains a number of `Modules`. A `Module` can be thought of as a bus or bank of same-type I/O channels. MEL currently implements the following `Module` types:

| Module | Description | Physical Units | C++ Type | 
|---|---|---|---|
|AnalogInput| Channels which read analog voltages | V | Voltage (aka double) |  
|AnalogOutput| Channels which write analog voltages | V | Voltage (aka double) |
|DigitalInput| Channels which read TTL logic levels| TTL | Logic enum | 
|DigitalOutput| Channels which write TTL logic levels| TTL | Logic enum |
|DigitalInputOutput| Channels which can read *or* write TTL logic levels| TTL | Logic enum |
|Encoder| A quadrature encoder input | counts | int |

`Modules` are contained within `Daqs` as member variables, and may be organized in different ways to match the physical hardware configuration. For example, the `Modules` on `Q8Usb` are accessed directly through the class itself (e.g. `q8.AO`, `q8.DI`, `q8.encoder`, etc.), while `MyRio` provides an intermediate abstraction for each connector interface (e.g. `myrio.mxpA.DO`, `myrio.mspC.encoder`, `myrio.mxpB.AI`).

