## Lab Synopsis
The lab consists of four tasks. The objective of this lab is to learn how to acquire a digital forensic image of a disk drive. The lab tasks focus on creating forensic images of different types, including dd and E01 formats. - Provided Lab Documentation

***

## TASK 1

Attach VHD Files

Steps:

1. Open Disk Management on your Machine

2. Navigate to the Action tab, and Attach VHD

3. Attach both VHD files that were created in the previous lab

***

### Task 2 

Using FTK Imager to create two dd forensic images from evidence #1

Steps:

1. Open FTK Imager and file, create disk image, physical drive, drive, finish

2. Select Image destination on D Drive under FOR-120 folder, as well as selecting dd image type and whatever evidence item information you care to, naming the image filename as well

3. Finish

4. Submit verification of the imaging

***

### Task 3

Using FTK Imager to create two E01 images of the FAT32 Volume on evidence #2 

Steps:

1. Open FTK Imager and file, create disk image, Logical drive, drive, finish

2. Select Image destination on D Drive under FOR-120 folder, as well as selecting E01 image type and whatever evidence item information you care to, naming the image filename as well and selecting 1 for compression

3. Finish

4. Repeat 

***

Detach VHDs in Disk Manager

***
### Task 4

Comparing hashes using [HashMyFiles](https://www.nirsoft.net/utils/hash_my_files.html) of the images created in task 2 and task 3

Steps:

1.
e01 logical dd physical
