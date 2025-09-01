## Lab Synopsis 
The lab consists of four tasks. The objective of the lab is to create virtual hard disks to simulate real hard disks. Using VHDs is much easier than real hard disks for our labs, so we will be using the virtual hard disks as an evidence drive or storage device. - Provided Lab Documentation

***

### TASK 1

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

### TASK 2

Detach the VHD

Steps:

1. Instead of clicking the graphical volume representation, right click the gray disk label to the right of the graphical volume representation and detach the VHD that way

<img width="315" height="385" alt="{14F9ECD9-6669-4D22-9841-1DF3E7D4E948}" src="https://github.com/user-attachments/assets/1d6dffb7-8cc4-48a5-a4c5-e0d592cdc2a5" />

2. Detach

***

### TASK 3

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

### TASK 4

Attach the original VHD, then detach all VHDs

1. Attaching original

<img width="378" height="186" alt="{C25A742F-90F2-4181-87E4-A432C8DC647C}" src="https://github.com/user-attachments/assets/a20e7671-7d0d-4f81-a035-11e82eda0ea9" />

2. How many disks are in the system?

<img width="564" height="416" alt="{1654844D-E1AA-43DE-B154-2BA8A5DF2CB1}" src="https://github.com/user-attachments/assets/637a36c9-2b2b-49e3-bc06-6b4ecc3d093c" />

> 4, the two we created with the combined three volumes, as well as the C: drive for my operating system, and an unallocated space

3. Detach all disks


3. Detaching all
Tech terms:

VHD (Virtual Hard Drive):

MBR (Master Boot Record):

GPT (GUID Partition Table:

NTFS (New Technology File System):

FAT32: 



Troubleshooting Steps:

Accidentally marked the partition as active, I used the diskpart command to navigate to remove the flag from the partition using the command diskpart list disk. Select disk (x), list partitions, Select partition (x), then type inactive to remove the flag

NTFS vs FAT32 Labeling: 

(Done in CDF persistent VM)