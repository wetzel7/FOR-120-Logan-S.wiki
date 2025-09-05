### What to do when acquired evidence:
Chain of custody
* Properly stored
Imaging (digital evidence)
Catalogue (visual documentation)

### Investigation Life cycle:

<img width="1020" height="394" alt="{FCB2E307-D9C8-4875-88E7-2B06919577C1}" src="https://github.com/user-attachments/assets/f43efc37-c15c-4eca-9cb1-acbcb77d6ff9" />

Keep power state the same, prevent losing data

Digital forensics acquisition, most important step in df

one chance

looking through files or booting up a computer will destroy evidence (cached records)(keep it the same)

if powered on already acquisition on scene

No matter the data type digital evidence is fragile and volatile (Prone to self destruction and prone to change)

### Things to consider:
> * Order of volatility
> * Imaging methods
> * Forensic image file formats
> * Capabilities of imaging tools
> * Keep continuity in mind
> * Write-blockers
> * Image validation
> * Documentation, chain of custody

<img width="1033" height="545" alt="{2C57EBCF-5CD0-4CC1-B21C-F2897F56E80A}" src="https://github.com/user-attachments/assets/bf6aff3c-73c9-4461-8729-18741006a4d8" />

Order of volatility graph

DF Images

cannot preform tasks directly on the original evidence, it would be considered contaminated

three copies at minimum


#### Copy vs Image:
Copy actual data of the file with no extra information like metadata

images capture metadata and other information on a drive

imaging an evidence drive allows capturing the entire drive bit by bit including files and data in slack space, swap files, and unallocated space (could contain deleted files)

#### clone vs image:

drive failed can replace with clone but not an image

forensics image is just a file

can compress and fragment an image

### Tips:

create two images from the evidence drive in case of corruption, using the second for further analysis

two different tools for image acquisition 

### Chain of custody:

<img width="1062" height="563" alt="{1004F113-FD69-483E-99BE-3E49DAAA790D}" src="https://github.com/user-attachments/assets/9bf52c03-ee8a-4be2-bacf-ac71ad58bf86" />

### Validating data acquisition

acquisition validation is used to ensure that the forensic image is identical to the source, just like using a hashing algorithm

data integrity should be verified using verification algorithms such as MD5, SHA-1, SHA-2, no matter the length of the input all outputs will have the same length

### Acquisition Methods:

#### Physical vs Logical

Physical image is entire drive, all zeroes and ones on drive

physical image of 1tb will generate image file of size 1tb

most common in df and is important when you suspect evidence has been deleted or modified

Logical Acquisition is part of the hard drive, certain volumes of the drive

For example, if a hard drive contains two partitions, D and E, the logical image would be data from E: drive or D: drive. 

#### Live vs Static

Live means target maching is powered on and running, helps collect memory contents, unencrypted data, passwords, open network connections

difficult to avoid contamination in live since tools and commands will change the time and dat of file access, use dlls or shared libraries, trigger malware, or reboot device

static when target machine is off

in such cases you can remove hard drive and connect it to a hardware write blocker or boot into a live forensics OS

write blocker prevents the modification of the hard drive since the device allows read only from the evidence drive

Emails, images, word docs, web activity, spreadsheets, slack space, swap files, unallocated drive space, deleted files

#### Local vs Remote

Local is when you have physical access to investigated system

remote is when you need network tools to create connections for acquisition 