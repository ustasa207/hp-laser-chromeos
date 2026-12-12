# HP Laser printers on ChromeOS (USB)

Print from a Chromebook to HP Laser printers that ChromeOS does not support out of the box, such as the **HP Laser 107a**. You keep using the normal **Ctrl + P** print dialog. No Linux container is needed.

> ⚠️ **This requires Developer Mode.** Enabling it **erases all local data** on your Chromebook and lowers its security. Read [Before you start](#before-you-start) first.

---

## Supported printers

All of these use the same HP driver (HP Unified Linux Driver, `rastertospl`):

| Series | Models |
|---|---|
| HP Laser 10x | 103a, 105a, 107a, 107w, 108a, 108w |
| HP Laser MFP 13x | 131, 133, 135a/w, 137fnw, 138 |
| HP Color Laser 15x | 150a, 150nw |
| HP Color Laser MFP 17x | 178nw, 179fnw |

**Tested:** HP Laser 107a on an Intel Celeron N4120 Chromebook running ChromeOS 16868.39.0.
**Other series:** the driver was checked on a PC and produced correct printer data for each series, but has not been tried on real printers yet. Please report your results.

Only **printing over USB** is covered. Scanning is not supported.

---

## Before you start

You need:

- A Chromebook with an **Intel or AMD processor** (x86_64). ARM Chromebooks (MediaTek, Snapdragon, Rockchip) will **not** work.
- A **personal** Chromebook. School and work Chromebooks usually block Developer Mode.
- The printer connected by **USB cable**.
- An internet connection. The installer downloads the HP driver from HP's server.

Be aware of the following:

- **Turning Developer Mode on (or off) wipes the Chromebook** (Powerwash). Back up your Downloads folder to Google Drive first.
- Developer Mode turns off some of ChromeOS's security protections.
- Every time the Chromebook starts, you will see an **"OS verification is off"** screen. Press **Ctrl + D** (or wait 30 seconds) to continue.
- **After every ChromeOS update you must run the installer again.** It takes about a minute.

> 💡 **How to check your processor:** open `chrome://system` in Chrome and expand `cpuinfo`. If you see *Intel* or *AMD*, you're fine.

---

## Step 1: Enable Developer Mode

> Skip this step if your Chromebook already shows "OS verification is off" when it starts.

1. **Back up your files.** Everything in *Downloads* will be erased.
2. Enter **Recovery Mode**: hold **Esc + Refresh (⟳)** and press the **Power** button.
3. What you do next depends on what the recovery screen looks like:
   - **Newer Chromebooks (menu screen):** use the arrow keys to choose **Advanced options** → **Enable developer mode** → **Confirm**.
   - **Older Chromebooks ("ChromeOS is missing or damaged"):** press **Ctrl + D**, then press **Enter** to confirm.
4. The Chromebook restarts and shows **"OS verification is off"**. Press **Ctrl + D**.
5. Wait while it prepares Developer Mode. This can take **10–15 minutes**. Don't turn it off.
6. Set up the Chromebook again and sign in.

Official guide: <https://chromium.googlesource.com/chromiumos/docs/+/master/developer_mode.md>

---

## Step 2: Download the installer

Save **`install-hp-laser-chromeos.sh`** to your **Downloads** folder. Don't rename it.

---

## Step 3: Open the VT2 console

The installer needs administrator (root) rights. On ChromeOS, the only place you can get them is the **VT2 text console**.

1. Press **Ctrl + Alt + →** (the *forward arrow* key in the top row, where F2 would be).
2. At `localhost login:` type **`chronos`** and press **Enter**.
3. To return to the normal desktop, press **Ctrl + Alt + ←**. The console keeps running in the background.

> ℹ️ **You can't paste into VT2.** Type the command by hand. Press **Tab** to auto-complete folder and file names.
>
> ℹ️ The terminal you get with Ctrl + Alt + T (`crosh` → `shell`) **won't work**, because `sudo` is blocked there.

---

## Step 4: Run the installer

Type:

```
sudo bash /home/chronos/user/MyFiles/Downloads/install-hp-laser-chromeos.sh
```

> A warning about *"script from noexec mount"* is normal. Ignore it.

**First run, or after a ChromeOS update:** the installer will say the system partition is read-only.

1. Answer **`y`**.
2. **Reboot** the Chromebook.
3. Go back to Step 3 and run the installer again.

**Second run:** the installer downloads the HP driver, verifies it, installs it, detects your printer and tests the driver.
When it asks **"Print a test page now?"**, answer **`y`**. A test page should come out of the printer.

---

## Step 5: Set up the printer in ChromeOS

You only need to do this once, or again if you removed the printer.

1. Go to **Settings → Advanced → Print and scan → Printers**.
2. Find your HP printer and choose **⋮ (three dots) → Edit**. If it isn't listed, use **Add printer** instead.
3. Next to the PPD file, click **Browse** and select from *Downloads* the file the installer named, for example **`HP_Laser_10x_Series.ppd`**.
4. Click **Save**.

Now print from anywhere with **Ctrl + P**. 🎉

---

## After every ChromeOS update

ChromeOS updates replace the system partition and remove the driver. You'll notice because printing fails with **"Failed – filter error"**.

To fix it, repeat **Step 3** and **Step 4**. That means one reboot in between and about one minute of work. You don't need to repeat Step 5.

Keep a copy of the installer on Google Drive.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `sudo: The "no new privileges" flag is set` | You're in the Ctrl + Alt + T terminal. Use VT2 (Step 3). |
| `Permission denied` | Start the command with `sudo bash`, exactly as shown. |
| "Driver self-test FAILED" | Take a photo of the last lines and open an issue. |
| Download fails | Download the driver manually from <https://ftp.hp.com/pub/softlib/software13/printers/CLP150/uld-hp_V1.00.39.12_00.15.tar.gz>, save it to *Downloads*, then run the installer again. |
| Test page prints, but Ctrl + P gives "filter error" | Possibly SELinux. As a temporary workaround (until the next reboot), run `sudo setenforce 0` in VT2. Please report it. |
| "No supported HP printer detected" | Check the USB cable and that the printer is on. The installer copies all four PPD files to *Downloads*, so pick the one for your series. |

---

## Uninstall

```
sudo bash /home/chronos/user/MyFiles/Downloads/install-hp-laser-chromeos.sh --uninstall
```

Then remove the printer in Settings.

**To leave Developer Mode completely:** restart, and on the "OS verification is off" screen press **Space** (older devices) or choose the option to turn OS verification on. **This wipes the Chromebook again.**

---

## How it works

HP's Linux driver works on regular Linux but fails silently on ChromeOS. When you turn on the driver's hidden debug log (`/tmp/rastertospl.lcf`), it shows the cause:

```
can not load shared library libscmssc.so: libstdc++.so.6: cannot open shared object file
ERROR: Smart CMS init failed. Aborted.
```

HP's helper library `libscmssc.so` needs **GNU libstdc++**. ChromeOS ships **LLVM libc++** instead. The library uses only 17 C++ runtime functions: `operator new` / `operator delete`, `std::nothrow`, `ios_base::Init`, and a few C++ ABI symbols.

The installer adds a **minimal replacement `libstdc++.so.6`** that provides exactly these functions. It depends only on `GLIBC_2.2.5`, so it works with any ChromeOS version. With it, the HP driver's output is **byte-for-byte identical** to its output with the real libstdc++. This was checked for all four printer series.

The full source code is in [`shim-source/`](shim-source/). To build it yourself:

```
gcc -O2 -shared -fPIC -Wl,--version-script=stdcxx.map \
    -Wl,-soname,libstdc++.so.6 -o libstdc++.so.6 stdcxx_shim.c
```

The installer places files in these locations:

| File | Location |
|---|---|
| CUPS filter `rastertospl` (HP) | `/usr/libexec/cups/filter/` |
| `libscmssc.so` (HP) and replacement `libstdc++.so.6` | `/opt/smfp-common/printer/lib/` |
| Color calibration files `*.cts` (HP) | `/usr/share/cups/model/uld-hp/cms/` |
| Unpacked HP driver package | `/usr/local/uld-hp/` |
| PPD file for ChromeOS settings | `~/MyFiles/Downloads/` |

---

## Legal

- This project **does not include any HP files**. The installer downloads HP's official driver package directly from HP's server and checks its SHA-256 checksum. The HP driver is covered by HP's own license agreement.
- The installer script and the replacement library are original work.
- "HP" and "LaserJet" are trademarks of HP Inc. This project is not affiliated with or endorsed by HP or Google.

**No warranty. Use at your own risk.**
