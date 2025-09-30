# Lab Synopsis
In this lab, we will create a bootable USB drive for digital evidence acquisition with the Windows Forensics Environment (WinFE). Windows will be used as the OS on the USB drive and we will use the free tool Rufus to install WinFE on the USB drive.


You will be given an external hard drive to install WinFE on it and a premade ISO, and a USB to use as evidence. If you want to try building your own ISO of WinFE, [here are the build instructions](https://drive.google.com/file/d/1MFZ0LR9V5ThTZuPrYkXCCfS9gFdaPvvr/view?usp=sharing). - Provided Lab Documentation

***

## TASK 1

Creating an evidence drive

1. Plug in provided USB

2. Using Disk Management delete existing partitions

3. Create a new NTFS partition

4. Select an unused drive letter 

5. Name the volume created "evidence"

6. Add a picture file and a PDF to the created volume

7. Answer the following questions:
> What is the disk number assigned to the USB? (PhysicalDrive#)
>
> What is the SHA1 hash of the evidence disk? (How are images verified in FTK image)

(Skip to here if evidence disk is created)

### TASK 2 

Create a bootable USB drive using Rufus

1. Download the [WinFE ISO](https://drive.google.com/file/d/1zZdB4aYr6nRt1GJ_y2JrrqnoSM5GPvTE/view?usp=sharing).

2. Download the latest version of [Rufus](https://rufus.ie/en/) or [Etcher](https://etcher.balena.io/) - only Rufus instructions are available.

3. Plug in the second given USB (bootable)

4. From Rufus, select your USB as the Device

5. Change "Boot Selection" to the WinFE ISO using the "SELECT" button 

6. Change the Volume Label to "WinFE FA25"

7. With everything configured, press the “START” button and let Rufus create the bootable drive. Note: you may need to change the drive letter for it to appear correctly in File Explorer. You can do this using Disk Management.

### TASK 3

Modifying Startup Menu

1. Restart host machine to locate the BIOS boot menu, selecting the Rufus'd USB to boot from 

2. Save Changes and exit to run the Bootable

### TASK 4 

1. Select the 64-Bit version of the Windows Forensics Environment

2. Language as English - US and accept the warning that pops up

3. Make sure all disks are presented and set to Read-Only

4. Mount Disk 1 (around 2tb, main storage for the workstation) and allow read/write. This mounts the D; drive to store the image.

5. Navigate the top dropdown menus to Disk Tools > Basic Disk Imager

6. Accept the next warning and enter case information, making sure that image location is set to the storage volume from the mounted Disk 1

7. Select the source disk (Evidence USB, Datatraveler USB) and press start

8. Once the imaging process has finished, shutdown the boot media (File > Shutdown).

9. Restart into regular OS to access FTK Imager, adding the new created image as evidence

10. Verify Hashes of the image 

### TASK 5

Reflection - Talk about what you have learned in this lab

This lab refreshed my knowledge of bootable OSs, Custom environments/OSs, and image creation. We used USBs to store evidence and bootables to use WinFE to create a basic disk image of the Evidence drive we were provided with. This lab used Rufus for the creation of the drive as well, another software I gained more experience with, as well as the accompanied Mini setup of WinFE, and mounting storage devices.

Does the hash of the image match the hash of the evidence disk?

No - We are unsure of why they are different but provided by the instructor image files and compress in ways that can alter the hash and that is our best guess as to why. Our image was read only so overwriting is not one of our prime suspects for the mismatch. There is also a Bad sector (60450816) that could have contributed to the hashing algorithm spitting out another altered hash

