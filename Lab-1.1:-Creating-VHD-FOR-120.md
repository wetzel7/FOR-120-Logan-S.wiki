## Lab Synopsis 
The lab consists of four tasks. The objective of the lab is to create virtual hard disks to simulate real hard disks. Using VHDs is much easier than real hard disks for our labs, so we will be using the virtual hard disks as an evidence drive or storage device. - Provided Lab Documentation

***

## TASK 1

Create a VHD

Steps: 

1. Open Disk Management on your Machine

2. Select a disk and navigate to the actions tab to create a VHD

<img width="564" height="447" alt="{995E16B1-5E69-4768-9FDB-A1CFB0258944}" src="https://github.com/user-attachments/assets/208f1a78-8328-4dd9-9d29-5e6bfe365c14" />

3. Create the VHD disk as the specifications below, 100MB labeled YourLastName_evidence1, 

<img width="564" height="447" alt="{9B053A7B-7AB2-4678-9E3E-491417425F14}" src="https://github.com/user-attachments/assets/51d54ecc-3c64-4dea-bd74-40efd71e3300" />

4. Initialize the created disk, making sure you can view it by setting the view tab to disk view and not by volume. Right click the created disk and click "Initialize" 

5. Right clicking on the graphical view of the storage in the bottom tab assuming you are viewing by the graphical view, click "New Simple Volume" to open the New Simple Volume Wizard, shown below

<img width="564" height="447" alt="{9CA9E66E-41D7-4448-A3E9-CF7D136F9C33}" src="https://github.com/user-attachments/assets/d2d1d7ac-e7d2-420b-b304-6c12827f13e5" />

6. Leave the first two pages you click through at the default, maximizing the space that will be formatted and assigning a drive letter. When you arrive at Format Partition, rename the volume to the same format, Savage_Evidence1 (YourLastName_evidence1)

<img width="564" height="447" alt="{BEB5B685-BF3B-4526-996A-52F0B3A9DD4D}" src="https://github.com/user-attachments/assets/dd0c9f65-a848-4c2f-af6b-3e9ea63b119a" />

7. After clicking finish you have successfully created a new simple volume on the VHD that you created, click finish. The volume you've just created will show up in Volume view from now on as it has been successfully initialized and created.

<img width="743" height="54" alt="{5D7BD4B6-1E75-4DD2-8A06-C22004BF6BFC}" src="https://github.com/user-attachments/assets/f68bf531-cbce-4ed7-bff1-0754b6d76b92" />

8. Add files to your VHD, it can be anything. I chose a song off of the Royalty mixtape from Childish Gambino from internet archive and a photo of a Ninja H2 Motorcycle

***

## TASK 2

Detach the VHD

Steps:

1. Instead of clicking the graphical volume representation, right click the gray disk label to the right of the graphical volume representation and detach the VHD that way

<img width="315" height="385" alt="{14F9ECD9-6669-4D22-9841-1DF3E7D4E948}" src="https://github.com/user-attachments/assets/1d6dffb7-8cc4-48a5-a4c5-e0d592cdc2a5" />

2. Detach

***

## TASK 3

Create an additional VHD with new specifications
* 200 MB in size
* YourLastName_Evidence2
* Split into two Volumes
* First: NTFS 100 MB, YourLastName_Volume1
* Second: FAT32, YourLastName_Volume2
* Add files to each

1. Savage_Evidence2:

<img width="376" height="465" alt="{DB1E587F-71B5-4295-922A-B07D54AC6BD6}" src="https://github.com/user-attachments/assets/e161b99b-f339-4da5-b4c1-9306e72866ee" />


2. Savage_Volume1:

<img width="495" height="389" alt="{7C19A413-9498-42F9-8528-954D09B90D90}" src="https://github.com/user-attachments/assets/33f95110-89fc-42d6-8f18-2c83ff5b190b" />


3. Savage_Volume2:

<img width="498" height="390" alt="{83299726-4F0E-47D7-8CD7-CDE8CC77961E}" src="https://github.com/user-attachments/assets/c564f3d6-231f-4bbc-8c0f-e60c960f703a" />

***

## TASK 4

Attach the original VHD, then detach all VHDs

1. Attaching original

<img width="378" height="186" alt="{C25A742F-90F2-4181-87E4-A432C8DC647C}" src="https://github.com/user-attachments/assets/a20e7671-7d0d-4f81-a035-11e82eda0ea9" />

2. How many disks are in the system?

<img width="564" height="416" alt="{1654844D-E1AA-43DE-B154-2BA8A5DF2CB1}" src="https://github.com/user-attachments/assets/637a36c9-2b2b-49e3-bc06-6b4ecc3d093c" />

> 4, the two we created with the combined three volumes, as well as the C: drive for my operating system, and an unallocated space

3. Detach all disks

***

## Tech terms:

VHD (Virtual Hard Drive): A virtual hard disk is a file format that simulates a physical hard disk drive, serving as a container for operating systems, applications, and data. [NordVPN](https://nordvpn.com/cybersecurity/glossary/virtual-hard-disk/?srsltid=AfmBOopQIkcisVWD7DDItl-ntlk-3lMu1dUEr8rG5x0z9-MSUQwav8aa)

MBR (Master Boot Record): A partitioning scheme for storage medium of computer systems typically alike to an HDD or SSD, containing information about how to load an OS and locate partitions of the storage medium [GeeksForGeeks](https://www.geeksforgeeks.org/operating-systems/mbr-vs-gpt-partition-in-os/)

GPT (GUID Partition Table): A modern partitioning scheme that offers more versatile functionality compated to MBR, as it uses 64-bit logical block addressing and 128 bits per unit for partitions that allows it to deal with capacity beyond 2 TB of data. [GeeksForGeeks](https://www.geeksforgeeks.org/operating-systems/mbr-vs-gpt-partition-in-os/)
> <table class="GFGEditorTheme__table"><colgroup><col><col><col></colgroup><thead><tr><th class="GFGEditorTheme__tableCell GFGEditorTheme__tableCellHeader" style="width: 233.333px"><p dir="ltr" style="text-align: center"><span>Parameter</span></p>

> </th><th class="GFGEditorTheme__tableCell GFGEditorTheme__tableCellHeader" style="width: 233.333px"><p dir="ltr" style="text-align: center"><span>MBR</span></p>

> </th><th class="GFGEditorTheme__tableCell GFGEditorTheme__tableCellHeader" style="width: 233.333px"><p dir="ltr" style="text-align: center"><span>GPT</span></p>

> </th></tr></thead><tbody><tr><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: center"><b><strong>Definition</strong></b></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>MBR is an older partitioning scheme that divides the disk in two types of partitions - primary and extended</span></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>GPT is a modern partitioning scheme that theoretically doesn't have any limitations on number of partitions but is limited only by the OS.</span></p>

> </td></tr><tr><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: center"><b><strong>Boot Loader used</strong></b></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>Master Boot Program stored at first sector of the disk</span></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>A special partition called - EFI, especially allocated for loading the OS.</span></p>

> </td></tr><tr><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: center"><b><strong>Addressing Scheme</strong></b></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>It uses 32-bit addressing scheme limiting the storage capacity to at most 2TB</span></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>It uses 64-bit addressing capable of dealing with 9.4 zeta bytes of storage capacity</span></p>

> </td></tr><tr><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: center"><b><strong>Compatibility</strong></b></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>It is commonly used with Legacy BIOS based sytems</span></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>It is commonly used with modern UEFI based systems</span></p>

> </td></tr><tr><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: center"><b><strong>Partition Limitation</strong></b></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>It supports a maximum of 4 primary partitions</span></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>Upto 128 partitions </span></p>

> </td></tr><tr><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: center"><b><strong>Data Integrity</strong></b></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>It doesn't support error detection mechanism and is less secure</span></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>It supports CRC-32 error detection mechanism</span></p>

> </td></tr><tr><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: center"><b><strong>Data Recovery</strong></b></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>No built-in mechanism for data recovery in this scheme</span></p>

> </td><td class="GFGEditorTheme__tableCell" style="width: 233.333px"><p dir="ltr" style="text-align: justify"><span>GPT stores the identical copy at the end of the disk of the partition table which is allocated in the beginning of the disk. It can be used incase of data corruption for recovery.</span></p>

> </td></tr></tbody></table>
> Table Via GeeksForGeeks

NTFS (New Technology File System): NTFS was first introduced in 1993 and is used in newer versions of Windows. It has characteristics such as Data recovery, multi-streaming, fault tolerance, security, extended file size, and file systems. exFAT is used where NTFS is not feasible due to data structure overhead and a greater file size limit that the standard FAT32 file system is needed [GeeksForGeeks](https://www.geeksforgeeks.org/operating-systems/difference-between-fat32-and-ntfs/)

FAT32 (File Allocation Table): FAT32 is an extension of previous file systems (FAT12, FAT16). Upgraded from FAT16, FAT32 was designed to overcome the limitations FAT16 had to add support for larger media, and was developed in the 1970s [GeeksForGeeks](https://www.geeksforgeeks.org/operating-systems/difference-between-fat32-and-ntfs/)

> <table><thead><tr><th style="text-align: justify"><p dir="ltr" style="text-align: justify"><span>Characteristics</span></p>

> </th><th style="text-align: justify"><p dir="ltr" style="text-align: justify"><span>FAT32</span></p>

> </th><th style="text-align: justify"><p dir="ltr" style="text-align: justify"><span>NTFS</span></p>

> </th></tr></thead><tbody><tr><td style="text-align: justify"><b><strong>Structure</strong></b></td><td style="text-align: justify"><span>Simple</span></td><td style="text-align: justify"><span>Complex</span></td></tr><tr><td style="text-align: justify"><b><strong>Maximum number of characters supported in a file name</strong></b></td><td style="text-align: justify"><span>83</span></td><td style="text-align: justify"><span>255</span></td></tr><tr><td style="text-align: justify"><b><strong>Maximum file size</strong></b></td><td style="text-align: justify"><span>4GB</span></td><td style="text-align: justify"><span>16TB</span></td></tr><tr><td style="text-align: justify"><b><strong>Encryption</strong></b></td><td style="text-align: justify"><span>Not encrypted</span></td><td style="text-align: justify"><span>Encrypted with Encrypting File System (EFS)</span></td></tr><tr><td style="text-align: justify"><b><strong>Security</strong></b></td><td style="text-align: justify"><span>Network Type Only</span></td><td style="text-align: justify"><span>Both local and network type</span></td></tr><tr><td style="text-align: justify"><b><strong>Fault tolerance</strong></b></td><td style="text-align: justify"><span>No provision for Fault Tolerance</span></td><td style="text-align: justify"><span>Automatic troubleshoot is present</span></td></tr><tr><td style="text-align: justify"><b><strong>Compatibility with Operating Systems</strong></b></td><td style="text-align: justify"><span>Windows 95/98/2000/2003/XP</span></td><td style="text-align: justify"><span>Windows NT/2K/XP/Vista/7/8/10, macOS X, Linux</span></td></tr><tr><td style="text-align: justify"><b><strong>Compression</strong></b></td><td style="text-align: justify"><span>Compression is not allowed</span></td><td style="text-align: justify"><span>Supports file compression</span></td></tr><tr><td style="text-align: justify"><b><strong>Accessing speed</strong></b></td><td style="text-align: justify"><span>Low</span></td><td style="text-align: justify"><span>Relatively higher than other File Systems</span></td></tr><tr><td style="text-align: justify"><b><strong>User-level disk space</strong></b></td><td style="text-align: justify"><span>Not present</span></td><td style="text-align: justify"><span>Present</span></td></tr><tr><td style="text-align: justify"><b><strong>Conversion</strong></b></td><td style="text-align: justify"><span>Allowed</span></td><td style="text-align: justify"><span>Not allowed</span></td></tr></tbody></table>
> Table Via GeeksForGeeks

## Troubleshooting Steps:

Accidentally marked the partition as active, I used the diskpart command to navigate to remove the flag from the partition using the command diskpart list disk. Select disk (x), list partitions, Select partition (x), then type inactive to remove the flag

NTFS vs FAT32 Labeling: NTFS allows for longer labeling of drives due to a more modern system design. The labeling for that was no problem, but when labeling the FAT32 volume there was an 11 character limit, an inheritance from the earlier FAT12 and 16 file systems, whereas NTFS comes with a 32 character label limit.

## Lab Reflection

This Lab was an introduction to creating, using, partitioning, and detaching Virtual Hard Disks. Throughout this lab I had to make use of various resources to create my own documentation. I learned about using the diskpart command to remove a flag from my first hard disk, I researched terms such as NTFS, FAT32, MBR, and GPT to gain a greater understanding of partition formats and file systems. This lab also referenced my previous experience creating VHD in FOR-100 with Professor Letourneau. 

(Done in CDF persistent VM)