# Lab Synopsis
The lab consists of four tasks. The objective of this lab is to learn how to acquire a digital forensic image of a disk drive. The lab tasks focus on creating forensic images of different types, including dd and E01 formats. - Provided Lab Documentation

***

## TASK 1

Creating a Physical Forensic Image

Steps:

1. Open Disk Management on your Machine

2. Navigate to the Action tab, and Attach VHD

3. Attach both VHD files that were created in the previous lab

4. Create an E01 physical image of evidence #1 VHD
> * Hash Verification for creation of image in lab deliverables
3. Deliverable 1, While you are going through the imaging steps what type of information does FTK Imager provide about each disk

***

## TASK 2

Creating Logical Forensic Images

Steps:

1. Create an E01 logical Image of the second volume of evidence #2 VHD (FAT32)
> * Hash Verification for creation of image in lab deliverables
2. Deliverable 2, What are the available volumes and their info in your system

## TASK 3

Comparing the Images

Steps:

1. Add both created images (physical and logical) to FTK Imager

2. Deliverable 3, Expand both images with dropdown menus, speak on the difference between them

* The Difference in the two images is not small. The Physical Drive NTFS has an orphan file which the FAT32 does not, NTFS displays my files when fully tree'd out and the FAT32 does not, the only thing seen in the Logical image is unallocated space and the FAT32 Partition which contains the root file that has the recycle bin, system volume information, and some deleted but unwritten files. The Physical image that contains the NTFS partition has a bit more going on, telling us that it is a basic data partition sized 98 MB that has all the files we saw under the FAT32 and more under the umbrella of the basic data partition. It contains the partition Savage_Evidence1 that is formatted with NTFS. It has an orphan file, the root, and displays the files i put into the VHD during lab 1.1

3. Deliverable 4, What does the physical image allow you to see that you cannot see in the logical image?

4. Deliverable 5, What is the difference between unpartitioned space and unallocated (free) space?

5. Close FTK Imager and detach the two VHDs that you have attached

## TASK 4

Reflect on what you learned in this lab

***

## Tech terms

Orphaned Files - The [orphan] section under the volume in FTK Imager is a folder that FTK Imager will group files and folders into when it doesn't know where to put them (E.X. When a record is missing and not parsed)

Red X on File FTK Imager -  a file marked with a red "X" indicates a file that was deleted from the original source but has not yet been overwritten by new data.

Unallocated - a portion of storage media that has not been allocated any files or documents, and while it appears empty could contain information available to forensic researchers using tools to find it.

Unpartitioned - raw space that has not been formatted for use 

The difference between them is that unpartitioned technically is not useable space whereas unallocated is “free” space that has not been used yet
compression 0