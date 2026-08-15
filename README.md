# Samsung Printer on Ubuntu (Samsung ULD Drivers)

> ⚠️ **NOTE: PROJECT STATUS**
>
> This repository was created **for personal purposes** and is published publicly as a reference.
> *   **No support is provided.**
> *   **No further development is planned.**
> *   Use all instructions **at your own risk**.
>
> If you run into problems, try checking the CUPS logs or refer to the original driver sources (links below).

## Description

A guide for installing and configuring the **Samsung SCX-3400** multifunction printer (and compatible models) on modern versions of **Ubuntu** (22.04, 24.04 and newer).

Official support for the Samsung Unified Linux Driver (ULD) was discontinued after HP acquired the division. This guide uses community-maintained scripts to install the legacy drivers on newer systems.

Tested on:
*   **OS:** Ubuntu 24.04 LTS
*   **WM:** Niri (Wayland) / GNOME (X11/Wayland)
*   **Hardware:** Samsung SCX-3400 Series

## Requirements

*   Working internet connection to download dependencies.
*   Printer connected via USB.
*   `sudo` privileges.

## Installing printer drivers

### 1. System preparation
Update packages and install the required utilities:

```bash
sudo apt update
sudo apt install git cups cups-client cups-common
```

### 2. Downloading and installing drivers
We use an adapted installation script (a fork of the original drivers).

```bash
git clone https://github.com/artixzenevich/samsung-unified-linux-driver.git
cd samsung-unified-linux-driver
sudo ./install.sh
```

### 3. Restarting the printing service
After installation, restart CUPS:

```bash
sudo systemctl restart cups
```

### 4. Configuring access permissions
A common problem is the user lacking printing permissions. Add your user to the `lpadmin` group:

```bash
sudo usermod -aG lpadmin $USER
```

> **Important:** After running this command you must **log out and log back in** (or reboot), for the changes to take effect.

### 5. Adding the printer
1.  Connect the printer via USB.
2.  Open **Settings** -> **Printers** (or in a browser `http://localhost:631`).
3.  Click **Add Printer**.
4.  `Samsung SCX-3400 Series` should appear in the list.
5.  When selecting a driver, choose **Samsung** -> **Samsung SCX-3400 Series** (or a similar name from the installed ULD package).
6.  Print a test page.

---

## Scanner setup (SANE)

The SANE project is used for the scanner.

### 1. Installing utilities

```bash
sudo apt install sane-utils simple-scan
```

### 2. Checking visibility
Connect the MFP and run:

```bash
scanimage -L
```

If you see a line like `device 'samsung:001:003' is a Samsung...`, the scanner is detected. Launch `Simple Scan` to use it.

### 3. If the scanner is not visible (Manual setup)
Sometimes you need to manually add the USB ID to the SANE config.

1.  Find your device ID:
    ```bash
    lsusb
    ```
    Look for a Samsung line. For example: `Bus 001 Device 003: ID 04e8:344f Samsung Electronics Co., Ltd`
    *   `04e8` — Vendor ID
    *   `344f` — Product ID

2.  Edit the config:

    ```bash
    sudo nano /etc/sane.d/xerox_mfp.conf
    ```

3.  Add the following line at the end of the file (uncomment or add a new one):

    ```text
    usb 0x04e8 0x344f
    ```

    *(Replace `0x344f` with your Product ID from step 1, if it differs)*
4.  Save (`Ctrl+O`, `Enter`) and exit (`Ctrl+X`).
5.  Reconnect the device and check `scanimage -L` again.

---

## Troubleshooting

*   **The printer prints "garbage" (unreadable characters):**
    *   Make sure the **Samsung ULD** driver is selected, not Generic PCL.
    *   Try the **HP LaserJet** driver (sometimes compatible).

*   **"Permission denied" error when printing:**
    *   Make sure you ran `usermod -aG lpadmin $USER` and **logged back in**.
    *   Check the service status: `systemctl status cups`.

*   **The scanner does not work in Simple Scan:**
    *   Try launching it from the terminal: `simple-scan`.
    *   Check the USB device permissions: `ls -l /dev/bus/usb/...`.

---

## Sources

*   [SANE Project](http://www.sane-project.org/)
*   [CUPS Documentation](https://www.cups.org/)

---

## License

This guide is provided "as is" (AS IS). You may use this text for your own purposes, but the author assumes no responsibility for any damage to hardware or software.