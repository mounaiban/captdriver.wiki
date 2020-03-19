USB printers can be used with virtual machines (VMs) hosted by KVM in Linux,
but attempts to run the VM without root privileges may result in restricted
functionality of the device, leading to mysterious errors and loss of device
function in the VM.

These problems are caused by the system blocking write access to USB devices.
For printers, this means being unable to use the device at all, a side-effect
of a security policy intended to prevent rogue actors from exploiting weaknesses
which may be found in USB devices.

Such problems are usually accompanied by system errors that are reported to a
terminal that is receiving messages from `stderr`, such as a terminal session
that is running `qemu-kvm` from a shell command line:

```
libusb: error [_get_usbfs_fd] libusb couldn't open USB device /dev/bus/usb/001/008: Permission denied
libusb: error [_get_usbfs_fd] libusb requires write access to USB device nodes.
libusb: error [_get_usbfs_fd] libusb couldn't open USB device /dev/bus/usb/001/008: Permission denied
libusb: error [_get_usbfs_fd] libusb requires write access to USB device nodes.
libusb: error [_get_usbfs_fd] libusb couldn't open USB device /dev/bus/usb/001/008: Permission denied

...
```
The message would be repeated ad nauseum.

To enable rootless write access a USB devices, a *rule* has to be established 
under `udev`. This is done by creating a plain text file in the 
`/etc/udev/rules.d/` directory, and filling it with rules which are written in
a declarative language.

In this example, a rule for a USB printer has been added to a file,
`/etc/udev/rules.d/99-lbp3k-qemu-rootless.rules`, with only a single entry:

```
ACTION=="add",SUBSYSTEMS=="usb",ATTRS{idVendor}=="04a9",ATTRS{idProduct}=="1337",MODE="0666"
```

> _PROTIP_: Please pay attention to the single equal between `MODE` and `"0666"`.
> Under the `udev` rule language, `MODE` is a variable-setting operation, while
> the others are in fact lookup operations.

This effectively opens up a USB device with a vendor-product ID of 
`04a9:1337` to write access by all users on the system.

The product-vendor ID of a USB device may be obtained by running `lsusb`,
as seen in the example below:

```
$: lsusb
...

Bus 001 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 008: ID 04a9:1337 Canon, Inc. CAPT Device

```


# References
Greg Kroah-Hartman, Kay Sievers, Dan Stekloff, et. al. [udev: Linux Dynamic Device Management.](https://mirrors.edge.kernel.org/pub/linux/utils/kernel/hotplug/udev/udev.html) Accessed 2020-03-20.
