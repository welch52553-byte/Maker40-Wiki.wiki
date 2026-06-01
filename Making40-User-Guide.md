# import VIA JSON and Flash Vial Firmware

Read this first. Making40 ships with VIA firmware by default. If you only want to use VIA for key remapping, you usually do not need to flash firmware; just import via.json in VIA. To use the Vial app, flash the Vial firmware first: xtia_making40_vial.bin. If you want to go back to VIA later, use the same QMK Toolbox process and flash xtia_making40_via.bin.

 #  How to use VIA and how to switch firmware
Files Needed
* VIA layout file: via.json
* VIA firmware: xtia_making40_via.bin
* Vial firmware: xtia_making40_vial.bin
* Flashing tool: QMK Toolbox
* A USB cable that supports data transfer

We also provide a Google Drive download link.:     https://drive.google.com/drive/folders/1iBYUZtdEzyd0pXuDr8JrQeTj0N_6wlfc?usp=drive_link

Do not mix up the files. via.json is only used for importing the keyboard layout in VIA. The .bin files are firmware files that can be flashed to the keyboard.

 ## **1. Import the JSON File in VIA**
Use this section when the keyboard is running the factory VIA firmware. After importing the JSON file, you can view and remap the keyboard in VIA.

### 1. Open VIA
Open the VIA webpage, then click Authorize device +.

<img width="590" height="369" alt="image" src="https://github.com/user-attachments/assets/7eb97d09-40d4-46ba-a151-30ffaeb8bca4" />

### 2. Show the Design tab
Open the Settings page and turn on Show Design tab. After this, the Design icon will appear at the top.

<img width="590" height="369" alt="image" src="https://github.com/user-attachments/assets/932e8d61-ea89-40f7-89c2-931865aa05d3" />

### 3. Load the JSON file
Go to the Design page, click Load, and select via.json from the provided folder.

<img width="590" height="369" alt="image" src="https://github.com/user-attachments/assets/dafaf592-58f9-4ecd-9c58-cdb8a05de255" />

### 4. Select via.json
In the file picker, select via.json and click Open. The exact file picker language may follow your operating system language.

<img width="598" height="359" alt="image" src="https://github.com/user-attachments/assets/11a7ae56-06ac-4f98-a9bd-482514ed4fc0" />

### 5. Connect the keyboard
When the device permission window appears, select Making 40 and click Connect. After it connects, you can remap keys in VIA.

<img width="590" height="331" alt="image" src="https://github.com/user-attachments/assets/a8b1e1e6-95c8-4227-ae01-d9f3afa3c0c7" />

VIA setup is complete. If VIA shows the Making40 keymap and key testing works normally, the JSON import was successful.


# **2. Flash the Vial Firmware**

**If you want to use the Vial app, follow the steps below to flash the Vial firmware.**
**Before flashing. Do not unplug the USB cable or close QMK Toolbox while flashing. Make sure the selected file is xtia_making40_vial.bin.**

### 1. Open QMK Toolbox
Open QMK Toolbox and keep the keyboard connected to your computer.

<img width="507" height="488" alt="image" src="https://github.com/user-attachments/assets/11340b70-4def-45d6-b849-93350f385f3d" />

### 2. Enter Boot mode
Unplug the keyboard. Hold ESC, then plug the USB cable back in while still holding ESC. When QMK Toolbox shows the device connected message, release ESC.

<img width="507" height="488" alt="image" src="https://github.com/user-attachments/assets/a72d8e98-61ce-4308-9f7e-e9008c83405d" />

### 3. Select the Vial firmware
Click Open and select xtia_making40_vial.bin. Confirm that Local file shows the Vial firmware file.

<img width="507" height="488" alt="image" src="https://github.com/user-attachments/assets/16356e76-67cf-4e62-8154-adfcba7304bf" />

### 4. Flash the firmware
Click Flash and wait for the process to finish. When the log shows Flash complete, flashing is done.

<img width="507" height="488" alt="image" src="https://github.com/user-attachments/assets/b13f28b0-fac6-40d4-a129-b4dd64eb06fe" />

After flashing Vial. Unplug and reconnect the keyboard, then open the Vial app. If Vial detects the keyboard, you can remap keys in Vial.

#  **3. Flash Back from Vial to VIA**

If you want to return to VIA firmware later, use the same QMK Toolbox flashing process. The only difference is that you should select xtia_making40_via.bin.
* Enter Boot mode: unplug USB, hold ESC, then plug USB back in.
* Click Open in QMK Toolbox.
* Select xtia_making40_via.bin.
* Click Flash and wait until the log shows Flash complete.
* After flashing back to VIA, import via.json again if VIA asks for a layout file.
You can switch between VIA and Vial. VIA firmware and Vial firmware can be flashed back and forth with QMK Toolbox. Flash the Vial firmware when you want to use Vial; flash the VIA firmware when you want to return to VIA.

#  **Troubleshooting**
* VIA cannot find the keyboard: make sure the keyboard is running VIA firmware, then import via.json again.
* Vial cannot find the keyboard: make sure xtia_making40_vial.bin has been flashed.
* QMK Toolbox does not show a device connected message: repeat the hold ESC and plug in USB step, or try another USB data cable.
* Flashing fails: do not repeatedly flash random files. Enter Boot mode again and confirm that the selected firmware file is correct.

* If you fail to enter DFU mode, first short the pins in the box shown in the figure, then connect the USB cable.

<img width="1063" height="803" alt="image" src="https://github.com/user-attachments/assets/19b4fd39-1c6c-4eb7-a8dc-d12090b7a23b" />







