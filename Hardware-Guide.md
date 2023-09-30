# Sensor interfaces

There are multiple hardware interfaces for getting hardware monitoring information and controlling the fan speed
on Dell machines. Each interface has its own limitations, peculiarities and quirks which need to be taken into account
when interacting with the sensors and/or fans.

## Legacy SMM interface

The legacy SMM interface is the oldest hardware interface available on Dell machines and originally the only interface
supported by i8kutils. The interface works by writing to some special x86 ioports which triggers a SMI on which the
system firmware reacts.

### Detection

This interface is not described inside the ACPI tables in any way, so the only way to detect its presence is to issue
a test command and see if the system firmware reacts. The problem is that this might confuse the system firmware on machines
which do not support this interface, so `dell-smm-hwmon` (the kernel driver used to talk with the hardware) only tries this
on whitelisted machines. You can override this by loading the driver with `ignore_dmi=1`, like this:

    sudo modprobe dell-smm-hwmon ignore_dmi=1

You might also use `force=1` to force enable all features even if the underlying machine might not support them.
**This also disables all blacklists of known buggy machines, so try to avoid this option!**

### Issues

Since triggering an SMI will cause the system firmware to temporarily suspend execution of the operating system, lags or
audio glitches might occur on some machines. Those lags might take as long as 4 seconds, and might affect all or only some
operations using this interface. Should your system be affected by this, kindly open a bug report on [bugzilla](https://bugzilla.kernel.org)
so that the offending feature is blacklisted in the future.

Additionally, some machines need a special command to switch to manual fan control. This special command is known to cause
issues on many machines, often causing suspend and/or keyboard issues. Because of this, the driver only enables this command
on a handful of whitelisted machines. Use the [dell-bios-fan-control utility](https://github.com/TomFreudenberg/dell-bios-fan-control)
to test if your machine supports this special command without issues. i8kutils currently does not support this, but future
version might support a similar functionality.

## WMI SMM interface

The WMI SMM interface is a new hardware interface available on modern Dell machines and not yet supported by i8kutils.
It utilizes the ACPI WMI interface to dispatch commands to the system firmware (usually results in an SMI too).

### Detection

The WMI SMM interface uses the GUID `F1DDEE52-063C-4784-A11E-8A06684B9B01` and shows up as a ACPI WMI device on supported machines.
In such a case, the directory `/sys/bus/wmi/devices/<GUID>[-NUMBER]/` should be present. This potentially
allows for auto detection without having to issue a test command.

### Issues

The WMI SMM interface has the same limitation as the legacy SMM interface, plus the fact that calling the ACPI firmware is slower
than writing to x86 ioports. Yet this might allow this hardware interface to be used on upcoming ARM64-based machines,
at least in theory.

## WMI DDV interface

The WMI DDV interface is also a new hardware interface available on modern Dell machines. It offers only sensor read access and
is thus not supported by i8kutils. Use the `sensors` utility from the [lm-sensors project](https://github.com/lm-sensors/lm-sensors)
to display the sensor readings. 

### Detection

Same as the WMI SMM interface, except that it uses the GUID `8A42EA14-4F2A-FD45-6422-0087F7A7E608`. The `dell-wmi-ddv` kernel
driver automatically binds to this interface and exports the sensor reading to userspace.

### Issues

Only sensor read access is possible, so no fan control is possible. On the bright side, usage of this interface is unlikely to
cause any lags or audio glitches.

## Token interface

The Token interface is yet another hardware interface found on nearly all Dell machines. It allows for getting and setting system
settings, the number and scope of which varies. Some tokens can be used to indirectly influence the fan speed, but directly
controlling the fans is not possible, hence why i8kutils does not support it. Use the `smbios-thermal-ctl` utility from the
[libsmbios project](https://github.com/dell/libsmbios) to influence the fan speed.

### Detection

The Token interface supports many transports, with the protocol itself being handled by the `dell-smbios` kernel driver.
Detection should happen automatically in most cases, otherwise a BIOS update might help.

### Issues

The fan speed can only indirectly be changed using various thermal profiles and similar tunables. This settings however are
enforced by the system firmware itself and thus need no daemon to control the fans.