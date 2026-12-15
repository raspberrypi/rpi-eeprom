# Raspberry Pi5 bootloader EEPROM release notes

## 2026-12-15: Wake for suspend on CEC <Routing Change> (latest)

* 2712: Wake from suspend on CEC <Routing Change>
  Add WAKE_SOURCES bit 6 to wake from suspend when the TV sends
  <Routing Change> to this board's physical address (WAKE_CEC_PA). Some
  TVs, e.g. LG, send this rather than <Set Stream Path> when the user
  selects the board's HDMI input.
* i2c_gpio: Only set the pin function when it changes
  Each SCL and SDA edge also called gpio_set_fsel, which disables
  interrupts and reads the function select register even when the pin
  is already an output. With the level write, that took about 0.9us
  per edge and limited the bus to about 330kHz.
* i2c_gpio: Use CM_OSCCOUNT to allow higher i2c clock frequencies
  rtos_delay waits on the 1MHz STC, so each delay lasted between
  n-1 and n us. Bus timing was limited to 1us steps, and requested
  rates were up to 32% slow, or 3% fast at 100kHz with a clock high
  time that could be under the 4us minimum.
* libfdt: Find the end of node names with a single memchr
  Bounds checking each byte made walking the device tree slow; this saves ~65 ms of Pi 5 DT and overlay processing.
* arm_loader: 2712: Fix CPU hotplug and hibernation in BL31
  Update the embedded BL31 so that a CPU switched off through PSCI can be
  switched on again. Previously CPUs 1-3 failed to come back online after
  CPU hotplug or hibernation.
* mbedtls: Restore the HTTPS network install download speed
  The mbedtls 3.6.7 update in the 2026-10-30 Pi 5 bootloader halved the
  network install download speed.
* Add fatal error logging to SPI flash
  A fatal boot error is not stored, so its cause is lost once the board
  restarts. Keep the error codes in the last sector of the read-only
  area so that the OS can read them over the mailbox.
* zlib: Calculate CRC-32 with the VPU vector unit
  Run 32 CRC-32 calculations side by side on the vector unit, one per 1 KB
  lane of each 32 KB block, using v32lookupml for the table lookups, and
  combine the lane results with a multiply modulo the CRC polynomial as
  zlib 1.2.12 does. This is 2.5 times faster than the table code on a
  Pi 4: 156 ms instead of 399 ms for a 29 MB kernel. Shorter buffers and the
  remainder of each buffer use the table code as before.
* Use warm boot for REBOOT_ON_FATAL_ERROR
  Prefer a warm-boot instead of toggling global-reset because some
  board designs don't have software controllable global-reset.

## 2026-12-02: Promote pieeprom-2026-12-02 to the default release (default)

## 2026-12-02: 2712: Fix an intermittent hang when booting from NVMe or USB (latest)

* 2712: Fix an intermittent hang when booting from NVMe or USB
  Since the 2026-11-29 release, a Raspberry Pi 5 booting from NVMe or USB
  storage could hang while loading the kernel or initramfs, mostly after
  a power cycle.
  See: See: https://github.com/raspberrypi/rpi-eeprom/issues/931
* sd_host: Allow an SD card 1 s to power up
  Bound the ACMD41 busy wait by time rather than by 500 polls, which take
  about 330 ms. The SD spec allows a card 1 s to finish powering up and
  some cards take longer than 330 ms:
  - A "0004G" 4 GB card takes 575 to 800 polls, so a Pi 5 never starts
  it.
  - A Phison SD256 256 GB card takes 650 to 700 polls, so a Pi 5 retries
  once on every boot.

## 2026-11-29: Promote pieeprom-2026-11-29 to the default release (default)

## 2026-11-29: Boot slot A if the A/B EEPROM journal is corrupt (latest)

* 2712: Always use config.txt for tryboot in a signed boot.img
* 2712: Stop the bootloader displays when firmware KMS starts
  The bootloader starts every HDMI output, using 640x480 if nothing is
  connected. Under firmware KMS that HVS channel keeps running and its
  end-of-frame interrupt is passed to the OS, so the OS gets two vsync
* 2711: rng: Fix a stall waiting for an RNG word
* 2712:  Boot slot A if the A/B EEPROM journal is corrupt
  A corrupt or ambiguous A/B journal in the SPI EEPROM could stop the
  bootloader from starting. It now boots slot A and the journal is
  recreated by the next update.
* PIO hardening in RP1 firmware
  Add some more range checking and a genuine bug fix in the RP1 PIO mbox
  support.

## 2026-11-23: Promote pieeprom-2026-11-16 to the default release (default)

## 2026-11-16: gencmd: Disable get_config 'set' if secure-boot is enabled (latest)

* gencmd: Restrict set_logging message to plain text
  The message was passed to logging_message as the format string, so the ARM
  could inject arbitrary text and format specifiers into the firmware log.
  Log it as a plain string of at most 62 printable characters and refuse it
  in secure-boot mode so that the ARM cannot write to the firmware log.
* gencmd: Disable get_config set if secure-boot is enabled
  Overriding config.txt values at runtime bypasses the signed config.txt,
  including thermal and voltage limits, so reject it in secure-boot mode.
  N.B. In secure-boot mode access to vcgencmd via /dev/vcio should be
  disabled or limited to to restricted user ids.
* nvme: Wait for CSTS.RDY to clear before enable
  The NVMe spec requires the controller to be disabled (CSTS.RDY == 0)
  before the admin queue registers are written and CC.EN is set.
  If the controller reports a fatal status during enable it will never
  set CSTS.RDY, so report an error instead of waiting for the full
  CAP.TO timeout.
* config: Default lock_device_private_key to 1 if secure boot is enabled
  lock_device_private_key is now a tristate which defaults to -1. If it
  is not set in config.txt then the device private key is read locked
  before the OS starts when secure boot is enabled in OTP, and left
  readable otherwise. Set lock_device_private_key=0 to keep the key
  readable with secure boot.
* arm_loader: Fix an occasional hang when stopping the boot watchdog
  With BOOT_WATCHDOG_TIMEOUT set, the firmware could hang just before
  starting the OS, so the boot watchdog reset the board and booting took
  about 25 seconds longer.
* resetctrl: Clear the reset flags after a reboot with BOOT_WATCHDOG_TIMEOUT
  With BOOT_WATCHDOG_TIMEOUT set, the reset flags reported by
  /proc/device-tree/chosen/bootloader/rsts were never cleared, so the
  power-on reset flag stayed set until the next power-on. They are now
  cleared after a watchdog reset, as they are without the boot watchdog.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/926
* ldconfig: Don't apply [gpioN=x] sections when the pin can't be read
  If the pin could not be read, for example an invalid pin number, the
  [gpioN=x] filter was skipped and the previous GPIO selection, normally
  the match-all state from [all], was kept. Settings under both
  [gpio99=0] and [gpio99=1] were then applied. Treat an unreadable pin
  as not matching, as the bootloader config parser does.
* resetctrl: Fix the rsts device tree property with BOOT_WATCHDOG_TIMEOUT
  With BOOT_WATCHDOG_TIMEOUT set, /proc/device-tree/chosen/bootloader/rsts
  and vcgencmd get_rsts always read 0. They now report PM_RSTS at boot.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/926
* Ignore gpio commands in autoboot.txt
  autoboot.txt is read from the boot media before boot.img is verified
  and is deliberately not signed, yet a gpio= line in it could set RP1
  pin function, level and pulls on a secure-boot device.
* arm_loader: Use vclib_memcpy in memmove_fast
  vclib_memmove copies backwards 16 bytes at a time when dst > src, making
  the initramfs and GZIP kernel moves ~15x slower.
* Fix vcgencmd on Pi 5
  vcgencmd stopped working with the recent bootloader mailbox hardening
  and reported ioctl_set_msg failed.
* 2712: Don't initialise RP1 in bootsys-ab
  bootsys resets RP1 and switches off the power LED itself, so doing it in
  bootsys-ab is redundant. Removing it drops the RP1 I2C boot code from
  bootsys-ab and its dependency on the s2ram resume state, keeping it
  minimal so that it rarely needs to be updated.
* Verify the GPT header CRC
  A corrupt primary GPT header which still passed the field checks was
  used instead of the backup header at the end of the device. Add a
  generic platform_crc32 function to util for the check.
* Continue the partition walk if a ramdisk fails to boot
  If a boot.img loaded from an SD / NVMe partition fails after it has been
  mounted (e.g. a partially written A/B slot) the bootloader moved on to
  the next boot-mode and then retried the same slot, so it never fell back
  to the other slot. Re-open the block device and continue the partition
  walk from the partition which provided the ramdisk, keeping the retry
  limit of that device.
* Don't retry the failed partition at the start of a partition walk
  The walk started at the partition selected by the reboot argument or
  autoboot.txt even though that partition had just failed to boot, so it
  was tried twice before moving on.
* display: Reduce the overhead of the HDMI diagnostics display
  Avoid drawing both displays twice and use vclib to optmise the memset
  calls. This can have a significant impact on download time for net-install.
* Detect small FAT32 volumes from the BPB layout
  FAT32 volumes with fewer than 65525 clusters, for example a 32MB
  partition formatted with mkfs.fat -F 32, were treated as FAT16 when the
  partition type did not identify the file-system (GPT or FAT16 MBR
  types). The root directory was then looked up as a FAT16 root area so
  files such as autoboot.txt were not found.
  Fixes: https://github.com/raspberrypi/rpi-eeprom/issues/818
* Use vector loads to copy USB MSD data from the uncached cache buffer
  Pi 4 used scalar loads from the uncached alias and Pi 5 used DMA. Both are slower than vclib_memcpy.
* Use vector loads to copy NVMe data from the uncached bounce buffer
  Scalar loads from the uncached alias limited NVMe file loads to ~25 MB/s, adding ~2s to Pi 5 NVMe boot.

## 2026-11-02: Promote pieeprom-2026-10-30 to the default release (default)

## 2026-10-30: 2712: Fix empty EEPROM public key in the ARM device tree (latest)

* 2712: Fix empty EEPROM public key in the ARM device tree
  The ARM device tree requests the public key after the OTP read lock is
  set so re-reading and re-validating it against OTP failed and the key
  was left empty. Return the copy verified earlier in the boot instead.
* Update embedded MBED TLS release.

## 2026-10-29: Add GET_PMIC_ADC mailbox tag (latest)

* HTTP_BOOT Support for http server busy
* Display http response in error message
* Improve program_arb error reporting
  On Pi 4, if the program_arb=1 OTP watermark revokes the bootloader, stop with LED error code 2 long 5 short instead of 3 long 1 short (SPI EEPROM error). The watermark is now only enforced if secure-boot is enabled. On Pi 5, recovery.bin now logs that program_arb is not implemented instead of silently ignoring it.
* arm_mbox: Add GET_PMIC_ADC mailbox tag
  Reads a range of PMIC ADC channels, like vcgencmd pmic_read_adc, without needing gencmd.
* ldconfig: Reset the [HDMI:n] selection with the other section filters
* recovery: Add HARDWARE_INFO to the rpiboot metadata
* arm_dt: Allow remapping an overlay to "none"
  Current HAT EEPROM support allows an overlay name of "none" to indicate
  that no overlay is required, with or without parameters. Adding the
  ability to interpret a remap to "none" in the same way makes it possible
  to launch a product with an overlay name but no supporting overlay,
  which leaves options open for the future without wasting time or
  cluttering up log output until then.
* Refresh the boot watchdog while hashing boot.img
  The boot watchdog is only refreshed from the poll state machine so the
  SHA-256 of a large boot.img runs without a heartbeat. PM_WDOG counts at
  most 16.8s so a signed image above about 154 MiB (~9.6 MB/s on 2711)
  resets the board after "Verifying" regardless of BOOT_WATCHDOG_TIMEOUT.
  Fixes: https://github.com/raspberrypi/rpi-eeprom/issues/914
* rpiboot: Only allow USB device boot when the ROM booted from USB device boot.
* Load customer public key over rpiboot
  For rpiboot, load the customer key over rpiboot instead of looking
  for it within the SPI flash. This enables rpiboot to load the 
  mass-storage-gadget on devices with blank / corrupted SPI flash or for 
  older images which did not support A/B boot.

## 2026-10-23: 2712: Bump the MFG version to 3 (latest)

* 2712: Bump the MFG version to 3
* TFTP: Explicitly mark truncated downloads as corrupt
* recovery: Preliminary support for setting bootrom ARB version in OTP to the value embedded in recovery.bin
  program_arb=1 (boolean)
* FAT: Fix potential infinite loop with FAT12

2026-10-22: HTTP: Improve HTTP status handling (latest)

* The code currently only handles specific responses and doesn't treat
  an unexpected response as an error. An unexpected response will be
  treated as the file contents and fail the signature check.
* PCIe - Replace 'all-memory' inbound window with a small PCIe window per
  root complex.


## 2026-10-21: platform_config: Disable HTTP redirects (latest)

* Disable HTTP redirects
  For safety disable HTTP redirects.
  If you change HTTP_HOST you can re-enable redirects with
  HTTP_ALLOW_REDIRECTS=1 in the eeprom config.
* board_info: Upstream DT uses bcm2712-d on D0
  Downstream DT loads a bcm2712d0 overlay on D0 devices to make the
  necessary changes. Upstream DT uses separate files, currently just
  bcm2712-d-rpi-5-b. Extrapolate this to other devices by creating a new
  processor name in board_info - bcm2712-d - for use when
  upstream_kernel=1.
* recovery: Add option to disable ROM SD/eMMC boot on 2712
  Setting the disable_sd_emmc_boot=1 recovery.bin config key permanently sets
  bit in boot-mode OTP rows during rpiboot provisioning. This cannot be undone.
* Reduce logging, skip absent MIPI ports
  Save time and reduce clutter while booting by reducing the severity of
  some I2C logging, and by not probing for cameras and displays on Pi 500
  which doesn't have ports for them.
* pi5: Fix usb_max_current_enable config setting
  The addition of the bootloader_allow_mfg_downgrade key in the 2026/09/23
  release conflicted with usb_max_current_enable key.
  Fixes: https://github.com/raspberrypi/rpi-eeprom/issues/899
* Fix platform_error_msg timestamps
  platform_error_msg bypasses the usual logging infrastructure, and has
  its own copy of the old ms -> cs bug. Fix that bug.
* Add I2C stuck bus recovery
  AQM0802A-FL-YBH display modules are prone to failure when the command to
  turn on the display is sent (possibly too little capacitance). When it
  fails it holds SDA low. The RP1 I2C control has a bus clear feature that
  ignores the apparently busy bus and churns out a few SCL cycles to
  unstick everything. Add code to detect that condition and activate the
  recovery mode.
* arm_loader: Reduce HAT probe I2C retries
  The various low-level I2C drivers include a number of retries; there
  is no need to repeat that process multiple times for each address,
  most (if not all) of which are likely to be absent.
* arm_loader: Splash screen before camera/display
  Move the point of the splash screen handling so it precedes any camera
  and MIPI display auto-probing.

## 2026-10-15: Support peripheral access mailbox for axi perf monitoring (latest)

* Support peripheral access mailbox for axi perf monitoring
  We support GET_PERIPH_REG and SET_PERIPH_REG on Pi0-4 to allow access to some,
  whitelisted, peripheral registers that the arm cannot acccess.
  See: https://github.com/raspberrypi/linux/pull/7671
* splash_screen: Added rp1 support
  Previously ignored rp1 support due to no spi driver
  Now I've written a driver, I have tied the rp1 i2c and spi
  drivers into the splash screen. Requires a minor backwards
  compatible change to the splash binaries
* 2712: mailbox for direct spi eeprom operations
  The rpi-spi-eeprom tool can use the mailbox to read, write and
  erase spi eeprom directly. Requires nospi10 in config.txt.

## 2026-09-25: Promote pieeprom-2026-09-25 to the default release (default)

## 2026-09-25: 2712: Fix memory corruption with vclog messages (latest)

* Fix memory corruption with vclog messages

## 2026-09-24: 2712: Initialise SDRAM with safe/high-temeprature refresh settings (latest)

* 2712: Initialise SDRAM with safe/high-temeprature refresh settings
  Update the SDRAM controller initialisation to start with the worst case
  refresh rate (for high temperatures). Later on, the SDRAM temeprature
  monitor will adjust the rate based on the temperature reported via the
  mode register.
* Set the MXL PHY LEDs in netboot mode

## 2026-09-23: Check MFG version when updating (latest)

* Remove trailing nulls in rpi-eeprom-config
  Fix a regression in the previous bootloader where trailing nulls
  characters could appear in rpi-eeprom-config.
* Check target-soc in pieeprom.sig during updates
  Recent versions of rpi-eeprom-digest add a "target-soc" tag to the
  pieeprom.sig file containing either 2711 or 2712.
  If this tag is present, then the bootloader will check that the
  target-soc matches before updating SPI flash. This avoids using
  the image size as the sole check for compatibility during bootloader
  self-updates.
* recovery: Check MFG version when updating
  If the MFG version of the image to update is less than MFG version in OTP
  then recovery.bin and self update will both fail to write the eeprom update.
  bootloader_allow_mfg_downgrade=1 in config.txt will bypass the checks
* 2712: Increment the manufacture version to v2
  Update the manufacture version to v2 to indicate support for
  alternate ethernet PHYs on Pi5.
* usb-pd: Set USB Comms Capable and No USB Suspend for USB device mode
  Set the USB comms capable and no USB suspend attributes for rpiboot
  and Linux dwc gadgets.
  See: https://github.com/raspberrypi/linux/issues/6569
* update rp1c0fw.bin
  Pull in RP1 firmware at 558c96910ac1231e107734ebe9babd7d29360218
* Version stamp file in eeprom
  EEPROM contains a version file for build date, git hash, mfgver etc.
  Partitioned images contain the main version file in the partition,
  and a bootsys-ab version file in the read only section.
  rpi-bootloader-version is the recommended way to get version details.

## 2026-09-15: Promote pieeprom-2026-09-12 to the default release (default)

## 2026-09-12: css: Move imx500 down the detection table (latest)

* css: Move imx500 down the detection table
  With the increased 300ms delay, this needs to go lower to reduce the
  average detection time.
* css: Fix delay missing when we go through the IMX500 detection path
  Also increase the IMX500 delay to 300ms to match the kernel's overlay
  value.
* arm_loader: Allow other PHY addresses for Pi 5
  Alternative Ethernet PHYs may have a different PHY address and may
  require an explicit post-reset delay.

## 2026-09-10: arm_loader: Reapply call to get_turbo_clocks when querying min clock (latest)

* arm_loader: Reapply call to get_turbo_clocks when querying min clock
  This is needed for pixel clock when running with force_turbo=1
  When we report min=max to kernel, it will never set them,
  so we don't know about its clock requirements
  See: https://github.com/raspberrypi/linux/issues/7564
* Move crypto functions to secure RAM
  All the crypto functions on 2712 now reside in the protected RAM region.
  There is no change to how they are used with rpi-fw-crypto.
* Fix TFTP signed booting
  When TFTP booting with signed boot, resolving the prefix should
  be done using the existance of boot.img rather than config.txt.
  See: #857
* 2712: Add RP1 fw init fatal error handler
  If the RP1 CHIP_ID is not recogized during the I2C init phase then
  stop with fatal error code. Previously, the bootloader would
  continue and fail with an assert intead.
* Print SFDP EEPROM capacity
  Print the capacity of the SPI flash chip from the SFDP table when available.
  The firmware does not rely on any SFDP data, but it can be helpful to see it
  when attempting to identify the SPI flash chip.

## 2026-08-12: Clear UV / OV PMIC power-on reset event for non-USB power supplies (latest)

* Fix USB-C cable orientation detection
  Fix a typo which caused the wrong register to be read when reporting
  the USB-C cable orientation in the bootloader HDMI diagnostics screen.
  Previously, this would only ever report CC1 instead of CC1 or CC2.
* Clear UV / OV PMIC power-on reset event for non-USB power supplies
  If the Pi is powered through the 40-pin header then it's possible for
  the under-voltage or under-voltage PMIC reset events to be set even
  if the PMIC didn't actually reset. Mask out these bits in the
  device-tree node to avoid suprious under-voltage warnings in the
  desktop.
* config: Switch more config string lookups to use the more effient macros
* plat_conf: Cache absent clock and pll overrides
* arm_loader_dvfs: Only update low voltage state when required
* power_2712: Cache last turbo state to avoid unneeded I2C accesses

## 2026-08-04: arm_mbox: Avoid slow calls every mbox message (latest)

* arm_mbox: Avoid slow calls every mbox message
  They are only meant to be called every 100ms (arm_loader_update_throttled_status)
  or 20ms (power_monitor_execute) but are called once per mbox message.
* arm_2712: Avoid waiting for an already consumed latch
  rtos_latch_try() acquires the latch if a message is already waiting
  (the IRQ handler released it).
* arm_dt: Store detected but unknown display ID in device tree
  For DSI displays where the ID provided by the MCU is unknown,
  store the value read in device tree so that userspace can do
  something.
* arm_loader_dvfs: Make enable request on unset clock quieter
  The current kernel does trigger this path during initialisation.
  Pull in RP1 firmware at d6df137696bdb672690a9f5117b332d2dc5bae47
* camera_subsystem: Account for CSS_CMD_DELAY with the read cache
  Store the elapsed time of the I2C read in the cache so that we correctly
  account for any CSS_CMD_DELAY commands in the read sequence and ensure
  they are correcly handled if cached.
* camera_subsystem: Cache the I2C transactions for efficiency where possible
  Some sensors share the same I2C address and id register locations, so
  we might save a few ms by caching i2c transactions in such cases.
* camera_subsystem: Cull unused cameras from the table
  These are never used and make the table noisy
  Pull in RP1 firmware at 1facd6e6fc3a1caaa3e3a225e5b5d9eb63471e16
* camera: Add autodetect for imx355 and imx662

## 2026-06-29: Fix auto_initramfs take 3 (latest)

* Fix auto_initramfs take 3
  The previous fix to avoid a double os_prefix in the initramfs path was
  wrong in three ways:
  1. It ignored the os_prefix when checking for the existence of the
  matching initramfs file.
  2. It didn't use any absolute path in kernel_file= when looking for the
  initramfs.
  3. It created a whole new path when one already existed.
  See: https://forums.raspberrypi.com/viewtopic.php?t=399185
* Revert "arm_ldconfig: Avoid double os_prefix on initramfs"
  This reverts commit 3992d6660028925ddde17479ddd949a857ef6cd7.
  See: https://forums.raspberrypi.com/viewtopic.php?t=399185
* dtoverlay: Permit writing dtb phandles
  Overwriting a phandle in a base DTB is usual a bad idea, but there are
  cases where doing so (or writing one into a target node that doesn't
  yet have one) can be useful. Rather than trying to do something clever
  and/or time-consuming, invent a magic property that enables such
  overwriting on a per-fragment basis.

## 2026-06-17: rpi-fw-crypto fine-grained locking (latest)

* rpi-fw-crypto fine-grained locking
  Crypto operations can be individually locked per key until after reboot
  using rpi-fw-crypto set-key-status. Reading, signing, hmac, setting key usage
  and generating a key can each individually be locked. Setting key usage and
  generating a key can be locked with lock_device_key_write=1 in config.txt.
* Use UTC for BUILD_DATE and BUILD_TIME
  Expand BUILD_TIMESTAMP using (date -u) for the human readable
  date / timestamp strings.
  See: https://github.com/raspberrypi/rpi-eeprom/pull/850
* fix wrap issue with platform_stc64
  It is unsafe to read lo and hi registers separately
  around the wrap point (every 71m)
* gencmd: Disable pmicrd and pmicwr if secure-boot is enabled
* arm_dt: Avoid incompatible overlay memory leak
  Overlay loading is now aborted early if the overlay map says that it
  isn't compatible. Unfortunately that error path leaked the memory used
  to hold any parameters passed to the overlay. Plug the leak.
* Stop the heartbeat with the watchdog
  There is no reason to keep the watchdog heartbeat going when the
  watchdog is stopped. Ensure the heartbeat is also stopped.
  See: https://github.com/raspberrypi/firmware/issues/2023
* arm_dt: Defer overlay_map loading until needed
  There is no need to load the overlay map if overlays are not being used.
  Defer the loading of overlay_map until it is actually needed, saving a
  few tens of milliseconds.
* arm_dt: Drop an overlay if remapping fails
  If the process of overlay name remapping explicitly fails by returning
  NULL, don't proceed to apply the overlay anyway - it has been rejected.
* Avoid an unnecessary relocation
  ARM64 kernels include a load address in the header, but others don't.
  For those cases, treat an explicit kernel_address setting as gospel,
  potentially avoiding an unnecessary relocation.
* Set RP1 UART baud to the value configured in eeprom config
  See: https://github.com/raspberrypi/rpi-eeprom/issues/765
* arm-loader: Restrict SET_VOLTAGE to core-voltage on Pi4 and newer.
  With LPDDR4 the SDRAM is initialised by Broadcom's DPFE
  firmware which does PHY training. Attempting to adjust the SDRAM
  voltage independently of this will just make the system less stable
  so switch off this legacy behavior on Pi4 and newer.

## 2026-05-27: Promote pieeprom-2026-05-26 to the default release (default)

## 2026-05-26: Make Pi 5 use the correct entropy source for kaslr-seed and rng-seed (latest)

* Make Pi 5 use the correct entropy source
  The kernel looks to Device Tree for the rng-seed and kaslr-seed values
  as sources of entropy. On Pi 5 the bootsys code enables the HWRNG, but
  for historical reasons these two DT properties were not using the
  resulting random data. Fix that.

## 2026-05-22: Allow string values to enable fragments (latest)

* Allow string values to enable fragments
  It can be convenient to write a string value to a property and enable
  the fragment containing the property with a single parameter. This
  commit makes it possible, even when the string doesn't have an obvious
  boolean value. If conditional (=,!) operators are used, a non-empty
  string is true and an empty string is false.
  See: https://github.com/raspberrypi/utils/pull/183

## 2026-05-20: recovery: 2712: reboot order and reboot arg option (latest)

* recovery: 2712: reboot order and reboot arg option
  Add support for set_reboot_order and set_reboot_arg1 in
  recovery config.txt, so that recovery.bin can set them when
  it has been loaded over rpiboot.

## 2026-05-17: rpi-fw-crypto can get and set key usage in otp (latest)

* rpi-fw-crypto can get and set key usage in otp
  A key usage descriptor can be stored and read from otp to identify
  what the key in otp is used for. The rpi-fw-crypto CLI provides
  the interface to do so.

## 2026-05-13: 2712: Add support for A/B bootloader updates (latest)

* Add support for A/B bootloader updates.
* arm_loader_dvfs: Clock driver refactor support kernel FW clock driver improvements


## 2026-05-11: 2712: Promote 2026-05-11 to the default release (default)

## 2026-05-11: 2712: Set bootloader mfg verison id to 1 (latest)

* 2712: Set bootloader mfg verison id to 1
  Advance the minimum version id to 1 to indicate support for new SDRAM
  variants.
* Add MFG_VER string for rpi-eeprom-update minver check
  On new boards, the minimum recommended version will be written
  to OTP. This will allow rpi-eeprom-update to check the minimum
  recommended version required by the hardware against the version
  field embedded in EEPROM image binary.
  strings pieeeprom.bin | grep 'MFG_VER:'
* pi5: Record hardware board information in OTP
  On Pi5 report minimal bootloader version via device-tree under
  /proc/device-tree/chosen/rpi-min-boot-ver.

## 2026-04-30: 2712: arm_boot: Enable turbo clocks before loading the kernel (latest)

* arm_display: Correct logging message hdmi_pixel_freq_limit
  Noticed in a raspinfo log file.
* Increase default v3d frqeuency on 2712d0
* pi5: arm_boot: Enable turbo clocks before loading the kernel
  Originally, for the entire boot ran at the idle-operating
  point. Subsequently, the default for intial_turbo was changed so
  that the kernel is started with turbo-clocks unless disabled
  via config.txt.
  This change enables the turbo-clocks as soon as it is safe as soon
  as the turbo voltage has been calibrated to speedup kernel loading
  and device-tree processing.
  This reduces boot time by approximately 1 second on a Pi5 booting
  from NVMe.

## 2026-04-27: Broadcom SDRAM firmware update to 4.72 (latest)

Broadcom SDRAM firmware update to 4.72

Update the Broadcom SDRAM firmware to 4.72 to support additional memory variants.

## 2026-04-14: Update recovery.bin to support more SDRAM variants (latest)

* Update the slow (non tuned) DDR init used by recovery.bin to support
  more SDRAM variants.
* Add an error code for the bootloader memory test.
  The bootloader contains simple memory test to validate
  that the DDR init firmware has completed successfully.
  If the DDR init firmware reports an error code then continue to
  display 8 short flashes. However, if the DDR init firmware is
  successful but the memory test fails then display 5 short flashes.
  This is very unlikely to fail in practise but is useful debug
  mechanism when stress testing boards e.g. different temperatures.
* Automatically reboot after a displaying a fatal error
  Change the fatal error handler to perform a hard reset after
  displaying the fatal error three times in a row instead of waiting
  forever. This change can mitigate intermittent hardware issues due
  e.g. power supplies, HATs or board temperature.
  Displaying the error pattern three times first rate
  limits reboots. If a faster reboot is required then the
  BOOT_WATCHDOG setting should be used instead.
  To disable this feature set REBOOT_ON_FATAL_ERROR=0 in
  the bootloader config.

## 2026-02-23: Fix partition walk for boot_ramdisk / secure-boot (latest)

* Fix partition walk for boot_ramdisk / secure-boot
  If secure-boot / boot_ramdisk was enabled and boot.img was not found
  then the bootloader would immediately exit the boot mode instead
  allowing the partition walk to run. Change the logic to allow
  retries if partition walk was enabled.

## 2026-02-06: config: Add support for customer OTP rows in conditional expressions (latest)

* config: Add support for customer OTP rows in conditional expressions
  Support conditional filter for eight customer OTP rows to be used by config.txt from Pi 1 onwards.
* pi5: Copy early bootloader UART logs into vcos logging
  Early bootloader loggings in bootmain are now available via 'sudo vclog -m'

## 2026-01-21: rpi-fw-crypto: Fix bad hmac arguments lock-up (latest)

* rpi-fw-crypto: Fix bad hmac arguments lock-up
  Improve argument validation so that a bad key-id or invalid private key
  can no longer cause a lock-up during HMAC operations.

## 2026-01-16: Assume eMMC for CM4/CM5 non-lite (latest)

* Assume eMMC for CM4/CM5 non-lite
  Attempt the fast path by skipping the SD interface condition command timeout on CM4/CM5 (non-lite) modules and enable eMMC mode directly. This saves ~250ms of the boot time.
* Don't stomp on RTC alarm state
  Preserve the RTC's alarm state so that it can be queried by the rpi-rtc
  driver.
  See: https://github.com/raspberrypi/firmware/issues/2011
* arm_loader: Apply rpifwcrypto lock permissions GET/SET USER OTP
  Previously, the GET/SET user OTP mailboxes would provide access to the
  device unique private key. Update the mailbox API to fail if the
  key has been locked via lock_device_private_key=1 in config.txt or
  the associated mailbox call.
  GET/SET user OTP fails by setting the result tag to the standard
  error code (0x80000000). The dedicate GET/SET private key continue
  to fail the entire mailbox operation to force vcmailbox to exit
  with a non-zero error code.
* cm5: Add support for 8-bit bus width eMMC

## 2025-12-09: Promote 2025-12-08 to the default release (default)

## 2025-12-08: arm_loader: Add machine ID derived from OTP values (latest)

* arm_loader: Add machine ID derived from OTP values
  Machine ID is generated and exposed in device tree as rpi-machine-id
* arm_ldconfig: Avoid double os_prefix on initramfs
  When using auto_initramfs we were picking up prefix from the kernel,
  but also adding os_prefix later:
  fname = prefixed_path(initramfs_file, os_prefix, temp_path, sizeof(temp_path));
  See: https://forums.raspberrypi.com/viewtopic.php?t=394238

## 2025-11-27: Stop partition-walk after boot-mode timeout/retries limit (latest)

* pi5: Write over-voltage config to the UART log
  Write the high level over-voltage configuration to the UART log for
  diagnostic purposes.
* Stop partition-walk after boot-mode timeout/retries limit
  Fix a fatal assert with USB boot where the partition walk could be
  retried after the USB timeout/retry limit had been reached.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/776
* rpiboot: Extend metadata to report status of operations
  Report success/fail status of recovery operations based on config.txt settings

## 2025-11-21: Allow longer overlay file paths (latest)

* recovery: Restore recovery_wait option
  Restore the recovery_wait config.txt option. If this option is set
  then recovery.bin will not rename itself or reboot. Instead flash
  the activity LED on completion.
  This option can be useful when creating an SD card to erase the
  EEPROM or program the RPIBOOT gpio on multiple devices.
  If recovery_wait=1 and recovery.bin is run from the SD card then
  indicate success of erase_eeprom=1 or program_rpiboot_gpio=N was
  set instead of requiring the EEPROM to be updated.
* Load RP1 firmware whilst DDR is initialising
* Allow longer overlay file paths
  load_dtoverlay uses the variable "filename" to hold the full path to an
  overlay. As such it should be declared using LDFILEPATH_MAX, not
  LDFILENAME_MAX.
  See: https://github.com/raspberrypi/firmware/issues/2004

## 2025-11-09: Promote 2025-11-05 to the default release (default)

## 2025-11-05: arm_loader: Add iommu_dma_numa_policy=interleave when needed (latest)

* arm_loader: Add iommu_dma_numa_policy=interleave when needed
  This applies a similar numa interleave for iommu dma kernel allocations.
  This includes buffers allocated for hevc and v3d.
  See: https://forums.raspberrypi.com/viewtopic.php?t=392666
* Rebuild RP1 firmware to reduce size.

## 2025-10-17: Enable background refresh on 2712d0 for all SDRAM sizes (latest)

* 2712d0: Enable background refresh on 2712d0 for all SDRAM sizes
  This provides a minor performance benefit.
* Update GPT to support 4K native sectors
  Bootloader logic updated to correctly interpret the GPT layout format specific to 4K native sector drives.
* recovery: Use ROM boot-mode flag to detect rpiboot mode
  In recovery-mode use the bootrom register flag to detect the
  original boot-mode rather than looking at whether the rpiboot
  usb-device boot driver is initialised.

## 2025-10-08: Fix accidental set of PM_RSTS bit 5 when stopping watchdog (latest)

* Fix accidental set of PM_RSTS bit 5 when stopping watchdog
  Fix an issue in the watchdog code where the raw PM_RSTS value
  was used as partition number. If HADWRF (bit 5) was set (on reboot)
  this could cause bit 10 to be set. If an OS didn't clear the partition
  flags on reboot then this could end up being treated as request to
  boot from partition 32.
* pi5: Preliminary support for 4K native sectors with NVMe drives
  Pi5 now supports 4K native sector NVMe drives. 
  This allows booting from drives with logical block size 4096, 
  while 512B drives remain compatible. With 4K sectors, storage density 
  increases along with improved reliability and efficiency.
  N.B. USB boot still requires a 512 byte sector size and there are
  no RPi OS disk images with a 4K sector format.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/577
* arm_dt: Report OTP SDRAM size via device-tree
  Report the SDRAM in gigabits via device-tree as
  /proc/device-tree/chosen/rpi-sdram-size-gbit. Scripts reporting the
  device-capabilities should use this value (if defined) instead of the
  memory-size field in the boardrev row.

## 2025-09-25: Apply UART_BAUD in early bootsys UART init (latest)

* Apply UART_BAUD in early bootsys UART init
  Update bootsys and fatal error handlers to use the user
  defined UART_BAUD rate.
* rpifwcrypto: Add support for ECDSA P-256 key generation

## 2025-09-23: Fix TFTP to allow larger files (latest)

* Fix TFTP to allow larger files
  Allow TFTP block counter to rollover to 0.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/720

## 2025-09-22: Add LZ4 decompressor (latest)

* Add LZ4 decompressor
  LZ4 gives a better compression ratio than the previously used CK compress. The bootloader can now decompress both LZ4 compressed files and CK compressed files.
* rpifwcrypto: Add GET_CRYPTO_PRIVATE_KEY mailbox API
  For provisioning, add a new mailbox API which returns the private key
  in DER format. The API will return an error if the key-status for
  the specified key is LOCKED.
* config: Add support for board_attributes in conditional expressions
  Add support for the board-attributes row in config.txt conditional
  expressions. This can be used to change boot behavior for
  Compute Module Lite / No-WiFi etc.
* board_info: Log the OTP board revision at startup
  Log the board revision plus the raw OTP value at startup.

## 2025-08-27: Fix PARTITION property to allow default (0) partition to be overridden (latest)

* Fix PARTITION property to allow default (0) partition to be overridden
  Fix the partition selection to allow the bootloader PARTITION
  property to override the reboot partition number if the reboot
  argument is 0 or > 31. Previously, it was only allowing
  partition numbers > 31 to be overridden.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/743
* Enable RPIBOOT in BOOT_ORDER / set-reboot-order
  Previously, rpiboot required the bootrom to have initialised
  rpiboot before running the firmware. Update the rpiboot
  initialisation so that rpiboot to be enabled after booting from
  SPI flash.
  This could be selectively enabled by setting BOOT_ORDER property
  (0x3) behind a GPIO conditional in the EEPROM config. On Pi5, the
  set_reboot_order config.txt option or mailbox property can be
  used to set a one-time boot-order on
  N.B. There is no timeout for RPIBOOT so this should only be set
  as the last boot mode OR used with a boot_watchdog.

## 2025-08-20: force_eeprom_read=0 disables HAT I2C (latest)

* force_eeprom_read=0 disables HAT I2C
  Although setting force_eeprom_read=0 has always prevented the HAT EEPROM
  from being read, with the recent changes to support Power HAT+s it does
  not prevent an early scan to see if such an EEPROM exists. This can be
  problematic for applications where the I2C0 pins have been repurposed.
  Change the inhibit logic to cut all HAT I2C probing off at the knees,
  including any automatic settings of usb_max_current_enable, as it should
  always have done.
  See: https://github.com/raspberrypi/firmware/issues/1985
* rpifwcrypto: Preliminary firmware support for rpifwcrypto API
* Add config.txt to block GET_CUSTOMER_PRIVATE_KEY mailbox API lock_device_private_key=1

## 2025-08-13: Enable the PARTITION_WALK property by default (latest)

* Enable the PARTITION_WALK property by default
  Previously, the new PARTITION_WALK which searches for bootable
  partitions after a failure had to be explicitly enabled. Change
  the default to be enabled by default. It can be switched off by
  setting PARTITION_WALK=0 in the EEPROM config.
* pi5: Fix read for cached copy of PMIC sequencer status
  Previously, this was overwritten by the RTC event status.

## 2025-07-17: Fix config key search which could cause camera_autodetect to fail (latest)

* Fix config key search which could cause camera_autodetect to fail
  The bootvar0 config property was added in the wrong section which
  could cause the config property search for some other properties
  to fail.

## 2025-07-17: arm_loader: Also require the early-watchdog property (latest)

* arm_loader: Also require the early-watchdog property
  The change correcting the implementation of dtoverlay_is_enabled had the
  unintended consequence of causing the firmware to enable the watchdog
  even though the user had not explicitly requested it. This is harmless
  on Linux because the watchdog driver takes over and disarms it, but on
  other operating systems this can lead to a reboot. Avoid this problem
  by also requiring the presence of a new property, "early-watchdog".
  See: https://github.com/raspberrypi/firmware/issues/1980
* helpers/config_loader: Add bootvar0 eeprom config that can be used in config.txt section expressions
  This allows an eeprom config setting (e.g. BOOTVAR0=0x10) to be set on a board
  which config.txt can use as a conditional expression (e.g. [bootvar0&0x10]).
* arm_loader: Fix boot-watchdog stop on Pi4
  Fix a problem where the boot_watchdog heartbeat timer was not
  stopped correctly which could cause it to clash with the kernel
  watchdog driver.

## 2025-07-03: Enable firmware UART output on the 40-pin header (latest)

* rp1_uart: Allow rp1_uart to be started earlier
  If enabled (with enable_rp1_uart) then the existing boot uart
  messages are redirected to the rp1 uart.

## 2025-06-29: Check for SD card overcurrent on Pi5 and Pi500 (latest)

* board_info: Use the Ethernet PHY address probed by the bootloader
  Use the Ethernet PHY address supplied by the bootloader in
  preference to the static configurations defined in start4.elf
* pi5: Fix overwrite of cache EEPROM config in secure-boot mode
  See: https://github.com/raspberrypi/rpi-eeprom/issues/719
* Check for SD card overcurrent on Pi5, Pi500 and Pi4
  Before booting, the bootloader now checks the SD power switch
  overcurrent signal. The overcurrent signal occurs if the SD
  card is damaged and has a short circuit which will cause it to
  get hot.
  If an over-current condition is detected the bootloader 
  switches off power to the SD card and waits five seconds before
  probing the SD card again. This error is displayed on the
  diagnostic screen, the UART and the activity LED (1 long, 2 short)
  flashes.
  The check can be switched to a non-blocking warning  by setting
  SD_OVERCURRENT_CHECK=0 in the bootloader config.
* Add a new error code pattern for SD overcurrent
  Add a new error pattern (1 long, 2 short) to signal SD card
  overcurrent.
* Enable RTC wakeup from POWER_OFF_ON_HALT=0
* Improve HAT+ current handling
  In shipping firmware, the current_supply value is only being used in the
  case of a normal (non-stacked) HAT+, but that is unnecessarily
  restrictive. Also, the presence of MODE0 and MODE1 power HATs is not
  reflected in the value of max_current.
  See: https://github.com/raspberrypi/linux/pull/6678

## 2025-06-20: Add support for a bootloader watchdog (latest)

* Add support for a bootloader watchdog
  Add support for a boot watchdog (using PM_RSTC hw wdog) which will
  trigger if the OS is not started within the specified amount of time. The
  watchdog is enabled by setting the BOOT_WATCHDOG_TIMEOUT=N (seconds)
  property in the bootlaoder config.
  The BOOT_WATCHDOG_PARTITION=P property can be set to pass a different
  partition number to the bootloader on reset if the watchdog
  is triggered.
  The boot watchdog is automatically cleared just before starting
  the OS and (optionally) enabling the kernel watchdog.
* pi5: Add a temperature monitor
  In early releases of the bootloader the fan would always be on
  during boot which can be distracting. Later releases switch off the
  fan until the OS has booted.
  This change adds some basic fan control from the bootloader to
  enable the fan if the temperature is above 85C.
  This may be useful if the Pi was shutdown by the OS because the
  temperature limit was exceeded.
  Since the Linux hwmon is not active at this stage the bootloader
  now implements the same logic to power off the Pi if the chips
  is more than 110C.
  The PMIC hardware automatically cuts power if the temperature
  is more than 125C.
* Skip first SD boot if no card detected
  On platforms with an SD Card detect signal, skip the first attempt to
  boot from SD if the card appears to be absent. This can save over a
  second on a cold boot, and a little under a second for a reboot.

## 2025-06-13: Update to include production test changes (latest)
* Update to include production test changes.

## 2025-06-09: NVMe: Fix loading of files > 32MB (latest)

* NVMe: Fix loading of files > 32MB
  Fix an NVMe boot bug which caused large contiguous reads >= 32MB to fail.
* Update setting alpha for 2712D0
  D0 moved the alpha blend mode from CTL2 to CTL0.
  Update the bootloader code to follow suit for those using
  the simple framebuffer
* dtoverlay: Fix node_is_enabled for implicit status
  The absence of a status property implies that a node is enabled. Update
  dtoverlay_node_is_enabled to match that behaviour.
  See: https://github.com/raspberrypi/firmware/issues/1970
* arm_loader: GET_CLOCKS: Set useful response length
  The kernel's firmware mailbox API does not make the actual length of the
  response available to clients, but other implementations may care.
  Continue to pad the GET_CLOCKS buffer with zeroes, but set the response
  length to minimally contain the useful content.
  See: https://github.com/raspberrypi/firmware/issues/1969

## 2025-05-13: Promote 2025-05-08 to the default release (default)

## 2025-05-08: Implement TCP window for net boot (latest)

* arm_loader: Correct some mailbox response lengths
  The GET_GENCMD_RESULT mailbox handler was setting the wrong response
  length, and GET_FIRMWARE_COMMIT_HASH and GET_FIRMWARE_VARIANT were not
  setting any length.
  See: https://github.com/raspberrypi/firmware/issues/1968
* Signed boot and HTTP boot mode
  HTTP boot mode is supposed to be disabled if signed boot is enabled and
  a host is not specified. The code is checking the http_secure flag to
  enforce this. But this is valid now we support custom CA certs.
  Only disable HTTP mode if we're using the default HOST.
* Implement TCP window for net boot
  The minimal IP stack used for https booting lacks the ability to cache
  packets received out of order, which can lead to severe slowdown when
  it happens. The problem seems to affect some ISPs more than others.
  The receive window implemented here copes with packet losses of 10%.
* netboot: Correct the TCP MSS
* rp1_net: Overwrite the length field
  Although concise, ORing in the packet length runs the risk of leaving
  some unwanted bits set. Ensure the length field is cleared before
  ORing in the required value.
* Correct msecs in debug timestamps
  The fractional part of timestamps in UART debug output was showing the
  100ths and 1000ths of a second, rather than 10ths and 100ths, causing
  strange sequences that appear to jump backwards.
* Implement GET_BOARD_MAC_ADDRESS on Pi5
  The Pi 5 EEPROM implements a subset of the original mailbox properties.
  Add GET_BOARD_MAC_ADDRESS to the subset.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/698
* Ensure the initramfs matches the kernel
  As far as is possible, both the kernel and initramfs are matched to the
  device. However, where multiple kernel variants can run on a device, the
  initramfs must be matched to the chosen kernel. Make that the sole rule
  for initramfs selection, rather than duplicating the device matching
  logic.
  See: https://github.com/raspberrypi/firmware/issues/1965
* Enable logging messages from OS loader
  Pi 5 EEPROM builds were missing the output from the main OS loading
  function, including some important diagnostics. Enabling the logging
  output from this loader code results in some near-duplicates, but is
  more user friendly and is available via "sudo vclog -m".

## 2025-04-07: arm_dt: Revert to using the max fan speed (latest)

* arm_dt: Revert to using the max fan speed
  It has been reported that the presence of a cooling fan at boot time
  can lead to a maximum observed fan speed of ~300 but a current speed
  of 0. The absence of a fan results in 0s for both metrics.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/690

## 2025-03-27: os_check: cm5: Check for CM5 specific dtbs (latest)

* os_check: cm5: Check for CM5 specific dtbs
  Check for BCM2712 support in bcm2712-rpi-cm5-cm5io.dtb
  or bcm2712-rpi-cm5l-cm5io.dtb on CM5 instead of bcm2712-rpi-5-b.dtb.
  This avoids needing to put os_check=1 or specifying device_tree
  in config.txt in minimal images for CM5.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/682

## 2025-03-19: Log the fan speed at boot (latest)

* Log the fan speed at boot
  Record the fan RPM (and the maximum seen) during boot, so that it is
  accessible using "sudo vclog -m".
  See: https://github.com/raspberrypi/rpi-eeprom/issues/678
* Add current_supply to HAT+ support
  Refactor the HAT library to make it more self-contained, and combine
  the I2C address detection and the reading of the EEPROM contents.
  Use it to allow the earlier boot stages to check for a current_supply
  setting in the EEPROM of a normal (non-stackable) HAT+.

## 2025-03-10: Promote 2025-03-10 release to default (default)

## 2025-03-10: Add [boot_partition] filter plus SDRAM init fixes (latest)

* Update SDRAM init timings to intermittent 8-flash SDRAM init errors
  on some boards.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/67
* config: Fix missing initialisation of selected_expr to 1 in config.txt
  Without an [all] section the new expression filter might default to
  false. This impacts the bootloader early parsing of config.txt
  for things like boot_ramdisk rather than the later config.txt pass
  for device-tree parsing.
* config_loader: Add support [boot_partition=N] as an expression filter
  The boot_partition tests whether the partition number N matches
  the number that the system is booting from. This expression is
  only supported in config.txt and is designed to make it easier
  to have common boot.img ramdisks in an A/B system where the
  conditional loads a different cmdline.txt file depending on
  which partition boot.img is loaded from.

## 2025-03-03: Fix bootloader pull configuration on 2712D0 (latest)

* Fix pull configuration on 2712D0
  2712D0 uses a horrendously sparse set of pad control registers. Make
  the pull-setting code sufficiently complex to cope.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/672
* Disable UARTA for CM5s without WiFi
  Just as CM5s without WiFI don't need the SDIO interface, the Bluetooth
  UART is unconnected. Disable the DT node to avoid kernel warnings and
  save some cycles.

## 2025-02-17: Promote 2025-02-12 to the default release (default)

## 2025-02-12: Fixup change to disable 3.7V PMIC output on CM5 no-wifi (latest)

* Fixup change to disable 3.7V PMIC output on CM5 no-wifi

## 2025-02-11: CM5 no-Wifi stability improvements (latest)

* recovery: Walk partitions to delete recovery.bin
  Previously, recovery.bin would fail to delete itself
  if the bootrom loaded recovery.bin where there are multiple FAT
  partitions and the first partition does not contain recovery.bin
  Update the rename code to walk the partition table to find
  the recovery.bin file to delete.
* pi5: Add config filter for simple boot variable expressions (experimental)
  Add support for a new bootloader/config.txt conditional filter
  which tests the partition, boot_count and boot_arg1 variables.
  Syntax (no spaces):
  ARG boot_arg1, boot_count or partition (EEPROM config stage only)
  [ARG=VALUE]      selected if (ARG == VALUE)
  [ARG&MASK]       selected if ((ARG & VALUE) != 0))
  [ARG&MASK=VALUE] selected if ((ARG & MASK) == VALUE)
  [ARG<VALUE]      selected if (ARG < VALUE)
  [ARG>VALUE]      selected if (ARG > VALUE)
  where VALUE and MASK are unsigned integer constants and ARG
  corresponds to the value in the reset register before the
  config file is parsed.
* pi5: Add a boot-count bootloader variable (experimental)
  Store the boot-count in a reset register and increment just
  before the boot-order state-machine. The boot-count variable
  is visible via device-tree /proc/device-tree/chosen/bootloader/count
  and can be read/set via vcmailbox
  GET: sudo vcmailbox 0x0003008d 4 4 0
  SET to N: sudo vcmailbox 0x0003808d 4 4 N
* pi5: Add user-defined reboot argument (boot_arg1) (experimental)
  Add support for a user-defined boot parameter stored in a reset-safe
  scratch register on BCM2712.  This is visible via device-tree at
  /proc/device-tree/chosen/bootloader/arg1 and via vcmailboxes
  GET arg1: sudo vcmailbox 0x0003008c 8 8 1 0
  SET arg1 to 42: sudo vcmailbox 0x0003808c 8 8 1 42
  or via config.txt
  set_reboot_arg1=42
  The variable is NOT cleared automatically and will persist until
  a power-on-reset.
* Enable overriding of high partition numbers
  Previously, the PARTITION=N bootloader config setting would only
  be used at power on reset or if the partition number passed to
  reboot was zero.
  Change the behaviour so that the bootloader config PARTITION
  property can override the reboot partition number if the reboot
  parameter is > 31.
* Disable WiFi PMIC output on CM5 modules without WiFi
  Disable the 3.7V WiFi power supply on CM5 modules which do not have a
  WiFi module fitted. This fixes some stability issues where a CM5
  would shutdown due to a spurious over-voltage condition on the
  non-connected WiFi power supply.
* Add memory barrier to the mbox handler
  Firmware issue 1944 reports receiving kernel warnings about firmware
  requests where the status return code is 0. This should not be
  possible, as handle_mbox_property always sets the top bit of the return
  code, with the bottom bit indicating success or failure. If the firmware
  had died, the firmware driver would report a timeout due to the lack of
  a mailbox interrupt, and that isn't happening.
  See: https://github.com/raspberrypi/firmware/issues/1944
* support dts files with size-cells of 2
  DTS files with a top-level #size-cells of 2 make a lot of sense for
  systems with a lot of RAM, but the firmware is currently inconsistent
  in its support for that. Fix up the other cases to honor #size-cells
  and #address-cells.
* Disable SDIO2 for CM5s without WiFi
  It has been observed that CM5s without WiFi hang on reboot. To prevent
  that, disable the sdio2 node on those devices.
  See: https://github.com/raspberrypi/linux/issues/6647
* arm_dt: Use dtoverlay_enable_node
  Convert the open-coded DT node status changes to use the new dtoverlay
  method dtoverlay_enable_node.
* dtoverlay: Add dtoverlay_enable_node
  Add a helper function for setting the status of a node.

## 2025-01-27: Walk the partition table if the requested partition is not bootable (latest)

* Walk the partition table if the requested partition is not bootable
  Previously, if the specified boot partition was not bootable the
  bootloader would stop and advance to the next BOOT_ORDER. If the
  new PARTITION_WALK option is set to 1 the bootloader will now
  check each partition in turn starting from the specified partition
  before advancing the BOOT_ORDER.
  This feature is intended for use with A/B systems to handle the case
  where autoboot.txt is missing / corrupted. This change enables
  the system to failover to the next available bootable partition.
  The autoboot.txt file is not scanned during the partition-walk
  phase i.e. there is no recursive processing of autoboot.txt files.
  This option is only supported on physical block devices
  (SD, NVMe, USB) and not RAMDISK. USB assumes a single high speed
  device, partition walks on multiple USB devices is not recommended
  and may cause timeouts.
* Improve keyboard handling in boot menu
  Try and make it more likely that we have enough time to perform key
  detection.
  Ignore mice, which were being enumerated and slowing things down.

## 2025-01-22: Promote 2025-01-22 to default release (default)

## 2025-01-22: Add DT /chosen property signed-boot boot.img hash (latest)

* Add DT /chosen property signed-boot boot.img hash
  Make the sha256 hash of the boot.img file available via
  device-tree /proc/device-tree/chosen/bootloader/boot_img_sha256 if
  signed boot is enabled.
* filesystem: GPT autoboot/reboot partition number fixes for Pi4 and older
* Fix problems when setting arm_freq_min=arm_freq and display clocks
  if performance governor is not enabled.

## 2025-01-14: Add set_reboot_order API (latest)

* Add set_reboot_order API and config.txt properties
  If set_reboot_order is defined in config.txt or set via vcmailbox
  then this will override the bootloader config BOOT_ORDER property
  on the next reboot. The parameter is stored in a reset safe register
  and is cleared by the bootloader after reading it.
  Typically, the config.txt value only be used via rpiboot to
  override the boot-order on the next reboot. Otherwise, it should
  reside in a conditional section so that the boot order is not
  overridden on every reboot.
  Example, test network boot
  sudo vcmailbox 0x0003808b 4 4 0xf4612; sudo reboot

## 2025-01-13: Improved SDRAM refresh timings for Pi5 16GB (latest)

* Improved SDRAM refresh timings for Pi5 - 16GB
* Add an option to wait for the power button to be pressed before booting.
  If POWER_OFF_ON_HALT=1 and WAIT_FOR_POWER_BUTTON=1 in the bootloader
  config then the bootloader will wait for either the power button
  to be pressed or an RTC alarm before booting. The wait state
  switches the PMIC to STANDBY mode which is the lowest possible
  power state.

## 2025-01-08: Update SDRAM refresh timings for BCM2712D0 products (latest)

* Update SDRAM timings for BCM2712D0 products.

## 2025-01-07: Fixup M.2 HAT+ detection (latest)

* Fix a potential timing issue introduced in the 2025-01-06
  release when enabling PCIE_PWR when booting from SD/USB.

## 2025-01-06: Stop the fan after after fan-probe (latest)

* Stop the fan after after fan-probe
  After the fan-probe has completed drive the fan PWM GPIO
  to high if a fan was detected and let the OS take over.
* Add SD_QUIRKS for hardware bringup / workarounds
  Add a new SD_QUIRKS flags property which can be used to
  disable high-speed mode (bit 0). Other bits are reserved for
  future use.
* Change uart_2ndstage default to 1 on Pi5
  Change the default to 1 because this gives useful diagnostics
  for device-tree loading with minimal overhead. Set uart_2ndstage=0
  or BOOT_UART=0 to disable this.
* Move M.2 HAT+ detection to early boot.
  Initialse M.2 HAT+ detection before DDR init to give NVMe
  drive firmware more time to boot.

## 2024-12-19: Disable fan PWM before shutdown (latest)

* Disable fan PWM before shutdown
  Drive the RP1 fan PWM GPIO high before entering the VPU
  sleep (POWER_OFF_ON_HALT=0) to stop the fan spinning.
* Disable fan PWM GPIO between RP1 init and fan probe
  Drive fan PWM GPIO high during early boot to disable the fan
  until it is probed during the device-tree setup stage.
  This stops the spinning at max rpm during network-install.
* arm_dt: enable_uart defaults to 0 on 2712
  The default value of enable_uart on 2712 is 0, regardless of the
  presence of the debug UART cable, so guarantee that the default is
  always set correctly.

## 2024-12-15: Add net install to boot menu (latest)

* Add net install to boot menu
  Press N (or shift).
* enable_uart: Require enable_uart=1 to enable RP1 UART console
  See: https://github.com/raspberrypi/rpi-eeprom/issues/643

## 2024-12-07: Enable banklow (and so NUMA) by default (latest)

* Enable banklow (and so NUMA) by default
  banklow=1 (2712) and banklow=3 (2711) give the best performance.
* enable_uart=1 now enables a Linix UART console on the 40-pin header
  unless a cable is detected on the dedicated boot-uart.
* Recreate internal bl31 stub from clean git tree to fix dirty commit message.

## 2024-11-27: rp1fw: Add FIFO_STATE & DRAIN_TX, fix CAN_ADD_PROGRAM (default)

* rp1fw: Add FIFO_STATE & DRAIN_TX, fix CAN_ADD_PROGRAM
  RP1 firmware eb39cfd516f8c90628aa9d91f52370aade5d0a55 adds methods
  to drain the TX FIFO and retrieve the state of both FIFOs. It also
  fixes the CAN_ADD_PROGRAM implementation, which was fatally broken.
* network-install - Update the UI to display the board model / variant.

## 2024-11-12: Promote 2024-11-12 to default release (default)

* Promote 2024-11 to the default release and archive older versions.

## 2024-11-12: Enable initial_turbo=60 by default (latest)

* net-install: Fix keyboard detection on hubs
* recovery: Always enable UART debug output on 2712
* Set POWER_OFF_ON_HALT defaults
  The default value for POWER_OFF_ON_HALT on CM5 and Pi 500 will be 1.
  Pi5 defaults to 0 for backwards compatibility.
* boot-time: Remove unnecessary 1 second delay when configuring DWC2 controller.
* Enable initial_turbo=60 by default
  This reduces the time to get load and decompress the kernel.
* logging: Remove superfluous newline on SDRAM refresh changed messages
* Fix initial_turbo duration
  The timeout counter for the previous implementation could run too quickly
  causing the initial-turbo timeout to end earlier than expected.
* rp1-fw: Add the mailbox firmware interface, and PIO support that uses it.
* rp1-fw: Turn off unused 25MHz Ethernet refclk

## 2024-11-07: recovery.bin - Update default release to latest version (default)

* Update recovery.bin to the most recent version required for CM5 and Pi500.
  (firmware version 2024-10-21)

## 2024-11-05: NUMA - Add system_heap.max_order=0 when needed (latest)

* NUMA - Add system_heap.max_order=0 when needed - configure this
  setting automatically depending on whether NUMA is enabled.

## 2024-10-21: Fix PCIe BAR issue for some switches  (latest)

* Fix PCIe BAR setup issue which prevented NVMe boot from working with some PCIe switches
  See: https://github.com/raspberrypi/firmware/issues/1833
* Boot-menu improvements
  Remain in the forced boot mode until the menu is used to select a different
  boot-mode or reset to the original boot-order.

## 2024-10-10: Add support to override the boot-mode at power on (latest)

* Introduce a new boot-menu feature where pressing SPACE at power on
  gives the user a one-shot option to select a different boot mode.
  e.g. Select USB boot if the default SD card is corrupted or unavailable.
* Display the bootloader network-install UI for longer on a cold boot to make
  this feature more visible to first time users.
  To revert to the previous behaviour remove NET_INSTALL_AT_POWER_ON=1
  from the bootloader config.
* Support non-UUID HAT mapping
  Extend the HAT map support to allow matching on product and vendor
  strings, as well as product ID and version. As a minimum, there must
  be a product string - if that matches, the other keys are considered.
  Without a product key, the UUID is compared as before.
* Remove requirement for GPT ptable array  to be at LBA-2
  See: https://github.com/raspberrypi/rpi-eeprom/issues/585
* 2712C1 clock manager improvements to slightly reduce idle power ~50mW saving
* Adjust SDRAM page-hold and auto-precharge to improve performance.
  ~2% improvement with Geekbench 6
* armstubs: 2712: Rebuild with updated max-power throttle and direct stream settings
  See: https://github.com/raspberrypi/arm-trusted-firmware/commit/fc45bc492dd655f9ea4893a384527341a48cf03d
* debug: Only display the program_pubkey log if configuring secure-boot
* Default to 2GB start for PCI bus addresses on 2711 and 2712
  This change also constrains the window size to 2GB, so all PCI bus address
  assignments fall below 4GB, avoiding a potential bug with 32-bit BARs in
  esoteric bus topologies (e.g. lots of GPUs).

## 2024-09-24: Promote 2024-09-23 release (default) (automatic update)

## 2024-09-23: SDRAM performance tuning (latest)
* Allow BANKLOW to be configured by SDRAM_BANKLOW parameter
* Manufacturing test updates

## 2024-09-11: Promote 2024-09-10 release (default) (automatic update)

## 2024-09-10: Fix lockup on 7" DSI panel clones (latest)
* Fix lockup regression with some 3rd party 7" DSI panels
  See: https://github.com/raspberrypi/linux/issues/6341

## 2024-09-05: Fix self-update if EEPROM is write-protected  (latest)
* arm_dt: Consult the hat_map for all HATs
* USB boot - ignore RP2 / RP3 MSD device in BOOTSEL mode.
* recovery.bin - Fix erase_eeprom to not block reboot_recovery
* Fix self-update to continue to boot instead of retrying forever
  if the EEPROM is write protected.
  https://github.com/raspberrypi/rpi-eeprom/issues/597

## 2024-07-30: Promote the 2024-07-30 release to default (default)

## 2024-08-14 - (recovery.bin) Add support for OTP metadata (latest)
* Update to recovery.bin to output metadata about OTP during rpiboot

## 2024-07-30: Optimized SDRAM timings for Pi5 8GB (latest)
* Optimize all-banks/per-bank refresh timings for Pi5 8GB
* Improve compatibility for booting from some USB SD card readers
    https://github.com/raspberrypi/rpi-eeprom/issues/527
* Add enable_rp1_uart=1 to config.txt to initialise RP1 UART0 immediately
  prior to starting the ARMs get earlycon on 40-pin header (pins 14,15)
  Also requires pciex4_reset=0 in config.txt, and
  earlycon=pl011,0x1f00030000,115200n8 in cmdline.txt

## 2024-07-25: Support CM4 nEXTRST on CM5 (latest)
* Drive nEXTRST on CM5 for CM4IO compatibility.
* Preliminary changes for CM5 Lite.

## 2024-06-11: Promote pieeprom-2024-06-05 to the default release (default)

## 2024-06-05: CM5 bringup changes (latest)
* Minor changes to support CM5 bringup and test.

## 2024-06-04: Fix [pi5] config.txt conditional state (latest)
* The [pi5] conditional statement should apply to the entire pi5
  family i.e. include cm5 as well.
* Bump SDIO bus priorities so that a GPU/RAM intensive process
  can't unnecessarily stall I/O.
* Assorted log message tidyups.

## 2024-05-17: Ignore bootloader updates for Pi5 on Pi4 - (latest)
* Add timestamps to UART log messages

## 2024-05-13: Add support for NVMe boot with PCIe switches (latest)
* Add preliminary support for booting NVMe devices behind PCIe switches.
  See: https://github.com/raspberrypi/firmware/issues/1833
* Fix MAX_RESTARTS parameter
  See: https://github.com/raspberrypi/rpi-eeprom/issues/576
* arm_dt: Support HAT EEPROM dtparams
* Fix reporting of the partition number via DT
  See: https://github.com/raspberrypi/rpi-eeprom/issues/575
* Resolve HID counting bug which caused Network Install to fail on some keyboards
  See: Fixes https://github.com/raspberrypi/rpi-eeprom/issues/574
* Pull PCIE DET_WAKE high by default on CM5

## 2024-04-20: Fix SDRAM refesh timing (default) (automatic update)
* Fix a possible performance regression on Pi5.

## 2024-04-18: Promote the 2024-04-17 release to the default release (default) (automatic update)
* Select pieeprom-2024-04-17.bin to be the new default release and bump the
  automatic update minimum version to this.

## 2024-04-18: Update RP1 firmware to extend PCIe L1 entry timeout to 32 us (latest)
* Extend PCIe L1 entry timeout to 32us
  Fix xhci soft reset on link-down
  Set useful xhci compatibility bits in GUCTL
  See https://github.com/raspberrypi/firmware/issues/1877

## 2024-04-17: Fix TRYBOOT flag in secure-boot mode (latest)
* Fix issue that caused the TRYBOOT flag to be lost in secure-boot mode.
* dtoverlay: Use %u when converting u32s to strings
   See: https://github.com/raspberrypi/linux/issues/6039
* Improved debug messages for secure-boot.
* Generate the bootloader diagnostics qrcode at run time.

## 2024-04-05: HAT+ fixes for max-current, custom CA cert for net install and enable over-clocking to > 3GHz (latest)
* bootloader: clock_2712: Remove restriction on arm_freq <= 3000
  See: https://github.com/raspberrypi/firmware/issues/1876
* arm_dt: Update max_current to match HAT value
* arm_dt: Remove unused legacy parameters (core_freq, arm_freq, uart0_clkrate and cache_line_size)
* Add support for custom CA cert for network install
    You need to specify
    HTTP_HOST=myhost.com
    HTTP_PATH=/path/to/files
    HTTP_CACERT_HASH=<hash>

    where <hash> is a sha256 hash of the der encoded ca certificate.
    CA cert is added using rpi-eeprom-config.
* Optimise Vbat current draw with charging disabled
* Display OTP boot status in UART log messages.
* Preliminary support for secure-boot OTP provisioning.
* Update PCIE DET_WAKE pinmux for D0 products

## 2024-02-16: u-boot loading and thermal throttling fixes (latest) (default)
* arm_loader: Move non-kernels back to 512KB
  See: https://github.com/raspberrypi/firmware/issues/1868

* Limit throttled frequency to OS requested frequency rather than
  config.txt frequency.
  See: https://github.com/raspberrypi/rpi-eeprom/issues/518

## 2024-02-14: Fix vcgencmd otp_dump and implement C(initial_turbo) (latest)
* Fix a regression that caused vcgencmd otp_dump to fail.
* Implement C(initial_turbo) on Pi5
  See: https://github.com/raspberrypi/firmware/issues/1864

## 2024-02-08: Adjust SDRAM refresh based on temperature (latest)

* Adjust the SDRAM refresh interval based on the temperature. This
  addresses the gap in performance between the 8GB and 4GB variants.
  See https://github.com/raspberrypi/firmware/issues/1854
* Preliminary support for signed boot.

## 2024-02-05: Add support for HAT+ POE HATs (latest)
* Add support for probing HAT+ POE HATs
* Implement DWC3 specific XHCI quirks

## 2024-01-24: NVMe boot fix for WD NVMe (latest)
* Add a workaround for an issue seen when booting with WD Blue SN550 NVMe SSD

## 2024-01-22: Add support for network-install (latest)
* Fix issue boot.img end sector check - STABLE
  See:  https://github.com/raspberrypi/rpi-eeprom/issues/521
* Fix handling of files that use the last cluster in the partition
  See: https://github.com/raspberrypi/rpi-eeprom/issues/521
* Fix SD card detection
  See: https://github.com/raspberrypi/rpi-eeprom/issues/523

## 2024-01-15: Add support for network-install (latest)
* Add support for Network Install
* Preliminary D0 firmware support

## 2024-01-08: Promote 2024-01-05 to default (automatic update)

## 2024-01-05: Fix handling of FAT files without LFNs.
* Fix issues with SFN entries sometimes being treated as LFNs
  see https://github.com/raspberrypi/rpi-eeprom/issues/514
* Add a dedicated message for "M.2 HAT" not being found instead of
  the generic 'unsupported boot order' message when NVMe boot is
  skipped.

## 2023-12-17: Promote 2023-12-14 to default release
* Bump to the default release now that the partition number fix is confirmed.

## 2023-12-14: Fix boot partition parameter (latest)
* Fix an issue where the boot partition parameter in PM_RSTS was cleared
  before being checked.
  https://github.com/raspberrypi/firmware/issues/1853
* Add a specific fatal error pattern for RP1 not found - 4 long - 3 short

## 2023-12-12: Promote 2023-12-06 to default release.

## 2023-12-06: Initialise DWC PHY (latest)

* Initialise the DWC PHY to enable DWC host+peripheral support under Linux.
  Requires https://github.com/raspberrypi/linux/commit/82069a7a02632aa60fa5c69415bf891ede7d6fd4
* Force PWM on 3V3 supply if cameras or HATs are connected or if power_force_3v3_pwm=1 in config.txt
  Resolves an image quality issue with the GS camera.
* Add support for C(arm_min_freq) < 1500 MHz (must be at >= 200 MHz)
* Manufacturing test updates for DVFS.

## 2023-11-20: Auto-detect support for PCIe expansion HAT (default + latest)

* Add autodetect support for PCIe expansion HATs
* Add PCIE_PROBE=1 to the EEPROM config for custom PCIe exapansion
  designs that do not support the upcoming HAT spec. This gives
  similar behaviour to CM4 where PCIe x1 is enumerated to discover NVMe
  devices.
* Fix loading of multiple initramfs images that are not 32-bit aligned sizes
  https://github.com/raspberrypi/firmware/issues/1843
* Kernel load performance improvement - remove a memcpy

## 2023-10-30: UPG watchdog support + SD reset fixes (default + latest)

* Fix SDIO / WiFi clock-setup for BOOT_ORDER=0xf14
* Fix SD power-on-reset
* Firmware support for improved watchdog driver
* Update DHCP Option97 to be R,P,i,5 on Pi5

## 2023-10-18: Display autodetect + HAT gpiomap (default + latest) (automatic update)

* Add support for HAT gpiomap for improved HAT compatibility.
* Add I2C probe for DSI display auto detect
* Automatically set dtparam=nvme if booted from nvme
* Fix network boot reset issue where only the first attempt works.
* Adding pciex4_reset=0 to config.txt will leave RP1 PCIe enabled when ARM stage is started.
* Prevent HDMI diagnostics being displayed immediately when waking after HALT.
* Update board-name - "Raspberry Pi 5"

## 2023-09-28: vcgencmd pmic_read_adcs fixes (automatic update)

* Fix the LDO names and current scaling codes
* Manufacturing test updates

## 2023-09-21: Power button and ACT LED improvements

* Fix bug where button press was not monitor for USB-C power supplies
  that were detected as < 3A.
* In USB boot mode automatically select max-current during a reboot
  (but not power on reset) to improve OS installation experience.
* USB-MSD stability improvements
* Remove the HALT error pattern and go to halt/standby immediately.
* Add support for HAT map.


## 2023-09-13: Initial release

* Initial manufacturing software
* Network Install is not available in this version
* rpi-eeprom-update uses self-update on Pi5 rather than recovery.bin.
  so that the update mechanism is the same on all boot-modes and the
  boot file-system is never modified by the firmware/recovery.bin.
  recovery.bin is still used by RPi Imager - bootloader update SD card images.
* Pi4 and Pi4 bootloader images and recovery.bin are not compatible.
  The 2711/2712 boot ROM ignores incompatible recovery.bin files.
