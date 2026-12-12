# Flashing from a computer

If you would rather not use the [Android app](Install-Android), you can flash the
firmware from a computer. On **Windows** this is done with the official
**M5Burner** utility, which downloads the xDripMon firmware for you — Arduino is
not required. **macOS** is the most involved option and is linked at the bottom.

> This project ships a single build for the **16 MB M5Stack cores** —
> **Basic 2.6 / 2.7, Fire, and Core2**. One binary covers all three. The two
> **1.54" ESP32-S3 boards** have their own builds, which M5Burner does not carry:
> flash them with esptool as described [at the bottom](#the-154-esp32-s3-boards).

## Windows

### 1. Install the M5Stack USB driver

Connect your M5Stack to your computer with the USB cable, open the device manager
(right click on the Start button > Device Manager) and check under **Ports (COM &
LPT)** if a new COM port appeared.

![Device manager showing the M5Stack COM port](images/pc-01-devicemanager.png)

**If a new COM port appears, no driver is needed: skip to
[Download and install M5Burner](#2-download-and-install-m5burner).**

If no port appeared, go to the
[M5Stack download page](https://docs.m5stack.com/en/download?id=usb%20driver),
section **USB Driver**, and download the driver matching your device:

- **CH9102 chip** (most recent Basic and Core2 units): `CH9102_VCP_SER_Windows`
- **CP2104 chip** (older Basic and Core units): `CP210x_VCP_Windows`. Also
  available from SiLabs:
  https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers

![M5Stack USB Driver download page](images/pc-02-driver-download.png)

In the Downloads folder, extract the .zip file, open the extracted folder and run
the installer for the correct platform type of the driver (x64 for most
computers).

![Extracting the USB driver .zip file](images/pc-03-driver-extract.png)

Next, Accept, Next, Finish.

Reconnect your M5Stack and check the COM port appears in the device manager.

> If you have previous versions of SiLabs drivers you might need to remove them
> in order to see the M5Stack serial port.

### 2. Download and install M5Burner

Go to the official M5Burner page
https://docs.m5stack.com/en/uiflow/m5burner and download the **Win x64** version.

![M5Burner download page](images/pc-04-m5burner-download.png)

From the Downloads folder, extract the .zip file, for example to `C:\`

**You can extract it wherever you want, but avoid a path name with spaces
inside.**

From the extracted folder, run `M5Burner.exe`

If Windows Defender SmartScreen shows a warning, click **More info** then **Run
anyway**. M5Burner is the official flashing tool from M5Stack, it is safe to run.

![Windows Defender SmartScreen](images/pc-05-smartscreen.png)

### 3. Get the xDripMon firmware

The firmware is published on M5Burner by the developer and is found with the
search bar.

1. In the **Device Type** list on the left, select **CORE** — the xDripMon build
   is published there for all supported cores (Basic 2.6 / 2.7, Fire and Core2).

2. Type **xDrip** in the search bar at the top and press Enter.

3. On the **xDripMon** result, click **Download**.

![Select CORE, search xDrip and click Download](images/pc-06-search-xdrip.png)

### 4. Flash the firmware

Once downloaded, the firmware entry shows **Remove** and **Burn** buttons. Click
**Burn**.

![The Burn button on the downloaded firmware](images/pc-07-burn-button.png)

A **Notice** warns that this is unofficial firmware. This is expected: xDripMon
is a community firmware, not published by M5Stack. Click **Continue**.

![Unofficial firmware notice](images/pc-08-notice.png)

The burn window opens:

1. Check your M5Stack is connected.
2. Select the **COM** port of your device (the one you saw in the device
   manager).
3. Select baudrate **921600**.
4. Click **Start**.

![Burn window with COM port and baudrate](images/pc-09-burn-window.png)

The firmware is written to your device, showing the progress:

![Burning in progress](images/pc-10-burning.png)

When it finishes, **Burn successfully, click here to return** appears. Click it
to return to M5Burner.

![Burn completed successfully](images/pc-11-done.png)

> **Troubleshooting:** if the burn fails or stops, try again with a lower
> baudrate (115200), use a different USB cable or USB port, and make sure no
> other program (Arduino IDE, serial monitor) is using the COM port.

Congratulations, you programmed your M5Stack.

Continue with **[Device setup](Device-setup)**.

## macOS

macOS has no bundled burner — it uses Homebrew + `esptool` from the command
line, which is the most involved route. The steps are identical to the original
project's guide; follow it and simply substitute **this project's** binaries from
the release zip (the `ESP32_16MB` folder):

**➡ [M5_NightscoutMon — macOS flashing guide](https://github.com/psonnera/M5_NightscoutMon/wiki/Mac)**

In short: install the CP210x driver, `brew install esptool`, then
`write_flash` the `bootloader`, `partitions` and `.ino` binaries from the
`ESP32_16MB` folder at offsets `0x1000`, `0x8000` and `0x10000`.

## The 1.54" ESP32-S3 boards

The **Waveshare ESP32-S3-LCD-1.54** (build `WS_LCD154`) and the **Spotpear
ESP32-S3-LCD-1.54** (build `SP_LCD154`) are not in M5Burner. Download the three
binaries of the matching `Binaries/<build>/` folder from the
[repository](https://github.com/psonnera/M5Stack_xDripMon/tree/main/Binaries) (or
the release zip), install [esptool](https://docs.espressif.com/projects/esptool/)
(`pip install esptool`), hold the board's **BOOT** button while plugging it in
(the Waveshare must be switched on first with its PWR button — no driver is
needed, the chip has native USB), then:

```
esptool --chip esp32s3 -p COMx write_flash 0x0 M5Stack_xDripMon.ino.bootloader.bin 0x8000 M5Stack_xDripMon.ino.partitions.bin 0x10000 M5Stack_xDripMon.ino.bin
```

Note the bootloader offset **0x0** (the M5Stack cores use 0x1000). Unplug and
replug (or press RESET) to leave download mode. The
[Android app](Install-Android) is the simpler route for these boards.

## Build from source

To compile it yourself instead of flashing the released binaries, see
**[Building from source](Building-from-source)** — required board package,
libraries and step-by-step Arduino IDE instructions.
