# Svaroskey application and Bootloader.

The embedded flash memory is divided in two partition: one dedicated to **Safe Partition** (alway ready to start and newer write from user updates), and the second one for application firmware.
The application firmware is more complex and can be update from the user through HID command and Safe Partition.
Otherwise the **Safe Partition** start always, and check if application there is, and is not corrupted (es. not complete update..), if all is ok, the safe application jump to user application and all work fine.
We can also provvide some additional check to prevent infinite reboot, by setting one additional flag to set if user application is end correctly, otherwise the safe application not jump any more.

The update, and the first user application flashing is done by the Safe Partition. This task is done in two way:

* user app never flashed: Safe application, remain in Safe mode and wait HID command to write new app.
* we are run in user app, and we want to update it: the HID command should put the board in SafeMode, by writing a flag in dedicate field, and then reset all board. When the board reboot, it remain in SafeMode, because we have overwrite the boot flag, and wait HID command to flash user application. At the end of application update, and all goes ok, one HID commands put the board to boot in the app at next reboot.



```
Embedded Flash Memory            Address
+--------------------------------+  0
|  Safe Partition HID            |
|       +------------------------|
|       | APP CRC, Boot App Flag |
|       +------------------------|
+--------------------------------+  0x123
|  Application Partion           |
|  User programmable from        |
|  Safe Partition                |
+--------------------------------+

```