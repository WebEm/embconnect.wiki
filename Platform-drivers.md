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
        u32             num_resources;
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

