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

### Task 2 

Create a bootable USB drive using Rufus

1. Download the [WinFE ISO](https://drive.google.com/file/d/1zZdB4aYr6nRt1GJ_y2JrrqnoSM5GPvTE/view?usp=sharing).

2. Download the latest version of [Rufus](https://rufus.ie/en/) or [Etcher](https://etcher.balena.io/) - only Rufus instructions are available.

3. Plug in the second given USB (bootable)

4. From Rufus, select your USB as the Device

5. Change "Boot Selection" to the WinFE ISO using the "SELECT" button 

6. Change the Volume Label to "WinFE FA25"

7. With everything configured, press the “START” button and let Rufus create the bootable drive. Note: you may need to change the drive letter for it to appear correctly in File Explorer. You can do this using Disk Management.