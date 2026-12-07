# BENTO RPi Installer

Prepares one Raspberry Pi based device at a time, from an unknown state to a working BENTO, in
one guided run. It says what your hands do next, in Thai and English, and writes the operating
system and BENTO. BENTO : : Make Anything.

This repository holds the released programs, the BENTO kit they install, and the signed list of
devices the program reads (`catalogue/`). It holds no source code.

โปรแกรมเตรียมอุปกรณ์ที่ใช้ Raspberry Pi ทีละเครื่อง จากสภาพที่ไม่รู้ว่ามีอะไรอยู่ ให้เป็น BENTO ที่ใช้งานได้ในรอบเดียว
บอกว่าต้องทำอะไรต่อทีละขั้น ทั้งภาษาไทยและอังกฤษ ที่เก็บนี้มีโปรแกรมที่ออกแล้ว ชุด BENTO ที่โปรแกรมติดตั้ง และรายการอุปกรณ์ที่มีลายเซ็นซึ่งโปรแกรมอ่าน
(`catalogue/`) ไม่มีซอร์สโค้ด

## Downloads

On the [Releases](https://github.com/wiroon/BENTO_RPi_Installer/releases) page, for the
reTerminal:

- **macOS on Apple Silicon: 0.3.1.** 0.3.1 itself has not yet written a real board. An earlier
  test build prepared one real reTerminal on macOS.
- **Windows and Linux, 64-bit Intel or AMD: 0.3.2.** Not yet tested on a real board:
  Windows/Linux: built and tested in VMs; first real reTerminal write on these OSes not yet done.

| System | State |
|---|---|
| macOS, Apple Silicon | Released in 0.3.1. 0.3.1 has not yet written a real board; an earlier test build prepared one |
| Windows, x86_64 | Released in 0.3.2. Built and tested in VMs; has not yet written a real board |
| Linux, x86_64 (`.deb`) | Released in 0.3.2. Built and tested in VMs; has not yet written a real board |

| Device | State |
|---|---|
| reTerminal (5-inch, CM4, eMMC) | Released on macOS (0.3.1), Windows and Linux (0.3.2). One real board written, by an earlier test build on macOS |
| Raspberry Pi 5 with TFT LCD | Has never met a real board, and the screen is not chosen. Not released |

**สำหรับ reTerminal** Mac ที่ใช้ Apple Silicon ใช้รุ่น 0.3.1 ส่วน Windows และ Linux (64 บิต Intel หรือ AMD) ใช้รุ่น 0.3.2
อยู่ในหน้า Releases รุ่น 0.3.1 เองยังไม่ได้ลองเขียนลงบอร์ดจริง ส่วนรุ่นทดสอบก่อนหน้าเคยเตรียมบอร์ดจริงมาแล้ว 1 เครื่อง บน macOS
**ยังไม่ได้ทดสอบกับบอร์ดจริง:** Windows/Linux สร้างและทดสอบบนเครื่องเสมือน (VM) แล้ว ยังไม่เคยเขียน reTerminal จริงบนระบบเหล่านี้
Raspberry Pi 5 ยังไม่เคยทดสอบกับของจริง และยังไม่ออก

Check what you download before opening it. `SHA256SUMS` is attached to each release:

```bash
shasum -a 256 -c SHA256SUMS                    # macOS
sha256sum -c --ignore-missing SHA256SUMS       # Linux
```

On Windows, `Get-FileHash <file>` in PowerShell, and compare with the line in `SHA256SUMS`.

## Before you start: this opens your device and erases it

- **Everything on the device is erased.** The operating system, your files and your settings
  are all overwritten, and cannot be got back. Copy off anything you want to keep first.
- **The reTerminal must be opened.** You take off the rubber feet, the back cover and the
  heatsink, and move a switch on the board. Opening a device may affect its warranty: check
  with the seller. Unplug the power first, and work on a soft cloth.
- **One device at a time.** Leave other USB drives unplugged. The program refuses a disk that
  does not match, and it asks for your computer's password before it writes.
- **Do not pull the cable or the card while it is writing.** It then has to start again from
  the beginning.

- **ข้อมูลทั้งหมดในเครื่องจะหาย** ทั้งระบบปฏิบัติการ ไฟล์ และการตั้งค่า กู้คืนไม่ได้ สำรองก่อน
- **reTerminal ต้องเปิดเครื่อง** ถอดยาง ฝาหลัง และฮีตซิงก์ แล้วเลื่อนสวิตช์บนบอร์ด การเปิดเครื่องอาจมีผลกับการรับประกัน
  ถามผู้ขายก่อน ถอดไฟก่อนทำ และทำบนผ้านุ่ม
- **ทำทีละเครื่อง** ถอด USB drive อื่นออกก่อน โปรแกรมไม่เขียนดิสก์ที่ไม่ตรง และจะถามรหัสผ่านคอมพิวเตอร์ก่อนเขียน
- **อย่าถอดสายหรือการ์ดระหว่างเขียน** ไม่เช่นนั้นต้องเริ่มใหม่ตั้งแต่ต้น

## Opening it for the first time

### On a Mac

This app is signed by no registered developer and has not been notarized by Apple, so macOS
stops it the first time.

1. Drag **BENTO RPi Installer** to Applications, and double-click it. macOS says it cannot
   verify the app. Click **Done**. Do not move it to the Bin.
2. Open **System Settings**, then **Privacy & Security**, and scroll down to **Security**.
3. Click **Open Anyway** beside the message about this app. The button stays for about an hour.
4. Enter your login password and click **OK**. After this it should open normally.

แอปนี้ยังไม่ผ่านการตรวจของ Apple ครั้งแรกที่เปิด macOS จะหยุดไว้ ให้ลากไปไว้ใน Applications ดับเบิลคลิก กด Done
แล้วเปิด System Settings > Privacy & Security เลื่อนไปที่ Security กด Open Anyway และใส่รหัสผ่านเครื่อง

### On Windows

1. Run the setup file. It is not signed: if Windows says "Windows protected your PC", click
   **More info**, then **Run anyway**. It installs for every user, in Program Files, and asks for
   administrator permission.
2. Once per computer, give the reTerminal's boot mode a WinUSB driver with
   [Zadig](https://zadig.akeo.ie): boot switch down, plug it in with USB-C, then in Zadig
   **Options** > **List All Devices**, pick USB ID `0A5C 2711` (it may be named `BCM2711 Boot`),
   choose **WinUSB** and click **Install Driver**. Change no other device.
3. Windows asks for administrator permission each time the program opens: it needs it to write
   to the board.

ตัวติดตั้งยังไม่ได้ลงนาม ถ้า Windows ขึ้นว่า "Windows protected your PC" ให้กด More info แล้ว Run anyway
ก่อนใช้ครั้งแรก ทำครั้งเดียวต่อเครื่อง: ติดตั้งไดรเวอร์ WinUSB ด้วย Zadig ให้อุปกรณ์ USB ID `0A5C 2711`
(reTerminal ตอนสวิตช์บูตลงและต่อสาย USB-C) อย่าเปลี่ยนไดรเวอร์ของอุปกรณ์อื่น

### On Linux

```bash
sudo apt install ./BENTO-RPi-Installer_0.3.2_linux-x86_64.deb
```

The package adds the USB rule the boot step needs. The program asks for your password (polkit)
each time it writes. ติดตั้งด้วยคำสั่งด้านบน โปรแกรมจะถามรหัสผ่านทุกครั้งที่เขียนลงบอร์ด

Every step, in Thai as well, is in `README-first-open.txt` attached to each release.

## What it does not contain

No operating system image is hosted here. The program downloads the maker's own image from the
maker's server, checks it against a pinned hash, and adds the BENTO kit to it on your computer.
The BENTO kit is published here as a release of its own (`kit-2.3.0-1`), and the program checks
it against its pinned hash too.

## Licences

The installer is Copyright (c) 2026 TESAIoT. Each download holds `THIRD_PARTY_NOTICES.md` and a
`licenses/` folder with the terms of what it bundles:

- **rpiboot** from Raspberry Pi's usbboot: Apache-2.0, and its firmware files under their own
  licence.
- **libusb**: GNU LGPL, source at https://github.com/libusb/libusb . `THIRD_PARTY_NOTICES.md`
  says how to rebuild rpiboot against your own copy.
- **The mass storage gadget** that is sent to the device over USB: a Linux kernel and root file
  system built by Raspberry Pi, under the GPL and other licences. Source: the
  `mass-storage-gadget64` branch of https://github.com/raspberrypi/buildroot .
- **IBM Plex fonts**: SIL Open Font License.
- **Rust crates and npm packages**: listed with their licence texts in
  `licenses/THIRD_PARTY_LICENSES.txt`.

These notices have not been legally reviewed.
