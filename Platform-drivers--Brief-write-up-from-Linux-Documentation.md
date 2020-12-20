
# Platform Bus
* This is a virtual bus used to connect devices on the busses with minimal infrastructure. 
* These are mainly used to integrate on-chip peripherals of the SOC(system on chip).
* On chip controller/devices which does not dedicated bus will use a virtual platform bus.
* Device enumeration happens through platform driver and device binding. 

# Platform Devices
Platform devices are devices that typically appear as autonomous
entities in the system. This includes legacy port-based devices and
host bridges to peripheral buses, and most controllers integrated
into system-on-chip platforms.  What they usually have in common
is direct addressing from a CPU bus.  Rarely, a platform_device will
be connected through a segment of some other kind of bus; but its
registers will still be directly addressable.

Platform devices are given a name, used in driver binding, and a
list of resources such as addresses and IRQs

## Platform_device defined in include/linux/platform_device.h 

<pre><font color="#87FFAF">struct</font> platform_device {
        <font color="#87FFAF">const</font> <font color="#87FFAF">char</font>      *name;
        <font color="#87FFAF">int</font>             id;
        <font color="#87FFAF">bool</font>            id_auto;
        <font color="#87FFAF">struct</font> device   dev;
        u64             platform_dma_mask;
        <font color="#87FFAF">struct</font> device_dma_parameters dma_parms;
        u32             num_resources;``
        <font color="#87FFAF">struct</font> resource *resource;

        <font color="#87FFAF">const</font> <font color="#87FFAF">struct</font> platform_device_id *id_entry;
        <font color="#87FFAF">char</font> *driver_override; <font color="#34E2E2">/* Driver name to force a match */</font>

        <font color="#34E2E2">/* MFD cell pointer */</font>
        <font color="#87FFAF">struct</font> mfd_cell *mfd_cell;

        <font color="#34E2E2">/* arch specific additions */</font>
        <font color="#87FFAF">struct</font> pdev_archdata    archdata;
};

</pre>

# Platform Driver
Platform drivers follow the standard driver model convention, where
discovery/enumeration is handled outside the drivers, and drivers
provide probe() and remove() methods.  They support power management
and shutdown notifications using the standard conventions

Platform drivers register themselves the normal way::

        int platform_driver_register(struct platform_driver *drv);

Or, in common situations where the device is known not to be hot-pluggable,
the probe() routine can live in an init section to reduce the driver's
runtime memory footprint::


## Platform_driver defined in include/linux/platform_device.h 

<pre><font color="#87FFAF">struct</font> platform_driver {
        <font color="#87FFAF">int</font> (*probe)(<font color="#87FFAF">struct</font> platform_device *);
        <font color="#87FFAF">int</font> (*remove)(<font color="#87FFAF">struct</font> platform_device *);
        <font color="#87FFAF">void</font> (*shutdown)(<font color="#87FFAF">struct</font> platform_device *);
        <font color="#87FFAF">int</font> (*suspend)(<font color="#87FFAF">struct</font> platform_device *, pm_message_t state);
        <font color="#87FFAF">int</font> (*resume)(<font color="#87FFAF">struct</font> platform_device *);
        <font color="#87FFAF">struct</font> device_driver driver;
        <font color="#87FFAF">const</font> <font color="#87FFAF">struct</font> platform_device_id *id_table;
        <font color="#87FFAF">bool</font> prevent_deferred_probe;
};

</pre>

# Platform device enumeration 
As a rule, platform specific (and often board-specific) setup code will
register platform devices::

        int platform_device_register(struct platform_device *pdev);

        int platform_add_devices(struct platform_device **pdevs, int ndev);

The general rule is to register only those devices that actually exist,
but in some cases extra devices might be registered. For example, a kernel
might be configured to work with an external network adapter that might not
be populated on all boards, or likewise to work with an integrated controller
that some boards might not hook up to any peripherals.

# Device Naming and Driver Binding

The platform_device.dev.bus_id is the canonical name for the devices.
It's built from two components:

    * platform_device.name ... which is also used to for driver matching.

    * platform_device.id ... the device instance number, or else "-1"
      to indicate there's only one.

These are concatenated, so name/id "serial"/0 indicates bus_id "serial.0", and
"serial/3" indicates bus_id "serial.3"; both would use the platform_driver
named "serial".  While "my_rtc"/-1 would be bus_id "my_rtc" (no instance id)
and use the platform_driver called "my_rtc".

Driver binding is performed automatically by the driver core, invoking
driver probe() after finding a match between device and driver.  If the
probe() succeeds, the driver and device are bound as usual.  There are
three different ways to find such a match

Whenever a device is registered, the drivers for that bus are
checked for matches.  Platform devices should be registered very
early during system boot.

When a driver is registered using platform_driver_register(), all
unbound devices on that bus are checked for matches.  Drivers
usually register later during booting, or by module loading.

Registering a driver using platform_driver_probe() works just like
using platform_driver_register(), except that the driver won't
be probed later if another device registers.  (Which is OK, since
this interface is only for use with non-hotpluggable devices.)

# [Link to platform device driver Example](https://github.com/WebEm/embconnect/blob/master/kernel_modules/platform_driver.c)
