The lab consists of four tasks. The objective of the lab is to create virtual hard disks to simulate real hard disks. Using VHDs is much easier than real hard disks for our labs, so we will be using the virtual hard disks as an evidence drive or storage device. - Provided Lab Documentation

TASK 1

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

TASK 2

Detach the VHD

Steps:

1. Instead of clicking the graphical volume representation, right click the gray disk label to the right of the graphical volume representation and detach the VHD that way

<img width="315" height="385" alt="{14F9ECD9-6669-4D22-9841-1DF3E7D4E948}" src="https://github.com/user-attachments/assets/1d6dffb7-8cc4-48a5-a4c5-e0d592cdc2a5" />

2. Detach

TASK 3


Tech terms:

VHD (Virtual Hard Drive):

MBR (Master Boot Record):

GPT (GUID Partition Table:

NTFS (New Technology File System):

FAT32: 

Troubleshooting Steps:

Accidentally marked the partition as active, I used the diskpart command to navigate to remove the flag from the partition using the command diskpart list disk. Select disk (x), list partitions, Select partition (x), then type inactive to remove the flag

(Done in CDF persistent VM)