# Lab Synopsis
The lab consists of three tasks. The aim of the lab is to practice opening an image as a virtual machine and investigate the contents of an image using AIM. - Provided Lab Documentation

***

## TASK 1

Image Mounting Using Arsenal Image Mounter

1. Ensure Hyper-V is enabled on Control panel, Control Panel > Programs > Turn Windows Feature On or Off

2. Mount the downloaded E01 file in Arsenal, mounting as Write-Temporary, recommended to delete differencing file option

3. Click the Launch VM button at the bottom

4. Configure settings as seen below and select "OK"
> <img width="683" height="370" alt="{498EB30B-74E7-462A-A69D-3A38EEFF609C}" src="https://github.com/user-attachments/assets/46075e36-265d-4d0e-a1d2-f6608d015408" />

5. Place the disk in offline mode by clicking "Yes" in the Disk not offline popup

6. Start the virtual machine by clicking the "Start" button

7. Username and Password login: ".\jane" "forensics"

## TASK 2

Basic Information - Interact with the image as you would a normal computer and answer the following questions:

1. What version of the OS is present?

Windows 10 Pro, Version 22H2, OS Build 19045.3803 

<img width="376" height="156" alt="{D647320A-BE42-49AD-A021-B4A59E5018E0}" src="https://github.com/user-attachments/assets/9e618360-4410-4fd0-b026-f5b9a4ee12e5" />


2. How many mounted partitions are present?

Two, you can tell by which partitions have an assigned drive letter

<img width="1124" height="117" alt="{E526DDCC-47AD-483D-B3CA-2C222C30B258}" src="https://github.com/user-attachments/assets/47106eb7-b114-4671-ad6b-ef748087aefb" />

3. How many animals are in the background image?

Four

4. How many users are on the system, what are their names?

Three, Jane, Bob, and Chance

<img width="574" height="186" alt="{3A1CF80D-A3C8-4614-9C9F-305F6B23918B}" src="https://github.com/user-attachments/assets/4b2bb731-a256-438a-af94-a7ce57c3f2d1" />

5. What web browser was configured to be the default browser?

Firefox

<img width="331" height="98" alt="image" src="https://github.com/user-attachments/assets/f0bd96c2-531c-4e8b-a86c-41a776248333" />

## TASK 3

Preliminary Analysis - Interact with the image as you would a normal computer and answer the following questions:

1. What applications are pinned to the taskbar?

GIMP, Calculator, File Explorer, Microsoft Edge

<img width="239" height="40" alt="{8D673AFE-A295-4913-A32A-49E87366D07F}" src="https://github.com/user-attachments/assets/d88b3a41-0572-48c6-8721-f8c6da7c7912" />

2. What animal was the user researching using the default browser?

Raccoons

<img width="580" height="349" alt="image" src="https://github.com/user-attachments/assets/5dccd89c-13f3-4203-b64c-b75bf647bf8d" />

3. What was the name of the file most recently opened by notepad? (windows jumplists)

tree says hi

<img width="429" height="500" alt="{2C38979E-247B-44F0-A284-3F826A523905}" src="https://github.com/user-attachments/assets/15b453dd-367f-4153-8246-6a8ae730c45c" />

4. How many pictures of ferrets are there (within user profiles or main views of partitions)? 

6 pictures

<img width="637" height="271" alt="{2564DBE5-7A0A-462F-A8A0-3E5E51791207}" src="https://github.com/user-attachments/assets/a1dcd65d-172a-4f65-882f-1d8dae067ea1" />

5. Are there any hidden files on the system? If so, what are they?

This file and one folder with two files in it, secret containing baby and password are all hidden files, top secret points us to secret in volume E as it tells us there is a ferret there, and there is, as well as a txt document containing user passwords

<img width="410" height="132" alt="{05F9DAE2-4FAC-453E-820D-B6E520677A8C}" src="https://github.com/user-attachments/assets/beb9bc58-3e3e-42dd-a50b-ea6fb00b919d" />


## TASK 4

Reflect on what you learned in this lab: This lab I learned to mount and launch a VM from an E01 image in arsenal image mounter, navigate menus to find specific settings, and see hidden files. I learned about jumplists and how they're used for a user's convenience and can also come in hand in forensic analysis. I learned about using file explorer to see and search for files, using search terms such as attributes:H and looking for specific file types, and that it is illegal to own a raccoon in Massachusetts 



## EXTRA CREDIT

Answer this question only using the image (you can open the answer to this question using your host) and provide a screenshot of the answer as well as how you found the answer: how old is Lake Champlain?

Lake Champlain is 450-480 million years old

<img width="613" height="238" alt="image" src="https://github.com/user-attachments/assets/106c9656-8bab-4c4a-ac3f-48f3ea25fbc6" />


<img width="1006" height="149" alt="{06E53EA3-6F84-4854-B44F-B1A00C6401F7}" src="https://github.com/user-attachments/assets/b2b1cb5b-3455-4eaa-a541-8d88c4cd736c" />
