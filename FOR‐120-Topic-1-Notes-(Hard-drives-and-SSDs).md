Topic 1: Hard disk internals including the structures, geometries, and basic types and speeds, as well as SSDs.

Why? Because knowing how data is stored can inform and influence how we analyze data and how its stored can impact how its recovered or corrected (corruption) 
Example: Someone trying to cover up a crime and mass deleting you need to know how to recover as much data as possible whether its HDD or SSD.

Three main mass storage technologies: Magnetic media, Non-Volitile memory, Optical media
Hard disks ~2 yrs, tapes ~20 yrs
Form factors: 3.5", 2.5", 1.8"
Sata vs Pata - Card edge connector (most common) vs Pin connector (older and used for server builds)

<img width="381" height="464" alt="{366F21DF-A61A-4F30-B498-AFC96D70D172}" src="https://github.com/user-attachments/assets/d3995c61-3d4c-4b54-8fe0-f94caf48390e" />

SCSI - Small computer system interface (Scuzzy) interface below

<img width="615" height="431" alt="{B2775E97-5DFB-4115-B1DE-FAE274943BB4}" src="https://github.com/user-attachments/assets/903b47fd-1a00-4d6b-9570-8944c724c27b" />

pata/ide interface

<img width="620" height="439" alt="{E5092AC8-DF51-4A0F-B75D-8046CEA12FC7}" src="https://github.com/user-attachments/assets/acb4560b-af02-469c-8e85-b7f79d54a29c" />

ide hard drive

<img width="612" height="419" alt="{35D3DD19-E0C5-4EFE-AC92-10F30B5997B1}" src="https://github.com/user-attachments/assets/65a5e99a-b7f9-4a3c-8e0e-f685f88a1e2e" />

Sata interface

<img width="634" height="426" alt="{D6A93560-CB1C-4B09-AD4B-604CA9FD2457}" src="https://github.com/user-attachments/assets/bc83a2ff-2d91-4d87-9c11-c0930cce141e" />

Currently SATA / SAS (Serial Attached SCSI)

<img width="631" height="349" alt="{7E4AA6A3-E8D0-4CA2-8222-CE56E621B878}" src="https://github.com/user-attachments/assets/d24be4b1-f5ad-4323-8b9d-5825a66b027e" />

IDE slowest, SAS fastest, also dependent on variants

<img width="483" height="237" alt="{961B0E1E-6A32-4435-B8D4-2B614EC26601}" src="https://github.com/user-attachments/assets/6a2d2a4b-4746-4de1-8a3d-fa8fb795fef2" />

Disk Drive Basics

<img width="601" height="410" alt="{EC979CA2-AD7C-4023-B349-2D858B18B84E}" src="https://github.com/user-attachments/assets/05603f75-7dcd-4e55-bd58-c359cf4a4011" />

Need to know power specs for cable kits, need to have the right connectors to even read / power the drive or else you aren't getting any data off, also certain ways of interfacing with HDD and SSDs that are tool specific, PCIE cards that can be inserted into computer allowing byte for byte through hard drives to view error codes, an important diagnostic and data recovery tool

Interface connector, Controller PCB, Actuator with arm that has a head that makes contact with platters to read and write. Actuator moves back and forth like windshield wiper, platters spin on spindle which is a motor and is where data is stored. Round, flat, magnetic or ceramic disk in the hard drive that holds the data, made of two materials, a substrate material and a magnetic media coating material similar to a dvd but more sensitive.
Every platter has two sides starting at zero and hard drives can have multiple platters, so platter 1 has side 0 and 1 and platter 2 has side 2 and 3.

Track: Concentric circles where all the information is stored; laser engraved. Modern disks contain over 10000 tracks, and each platter within a drive will have the same amount of tracks. Width of track 0.115 mm or less

<img width="745" height="395" alt="{AA58AF8A-09C6-418B-ADE1-F6DC9F1E8BA6}" src="https://github.com/user-attachments/assets/e202f81e-67f0-47ce-b85c-e51bda81880d" />

areal density is the measurement of how many bits are on a track, not so close that they merge and bleed but close enough to enhance storage space
tracks also start from zero, starting from the outside making their way in

<img width="569" height="360" alt="{6E73132E-6F11-4301-ACF6-C79780961515}" src="https://github.com/user-attachments/assets/8dde57d6-a74a-4566-a71d-1ce4001d7bf0" />

Sectors are collections of bytes that is a small reserved space within a track -  a set number of bytes within a track, usually standard is 512 bytes or 4096 bytes for newer

Number of cylinders = number of tracks, a group of tracks in a hard drive that can be accessed at a time by the read write head, so refer to the cylinder and not track number.

<img width="486" height="268" alt="{C91C23C0-E219-4E95-921A-344C9CB09998}" src="https://github.com/user-attachments/assets/58c613ad-fab2-4454-84c2-6f74902f7302" />

actuator coming into contact with track 0 on means collectively you're on cylinder zero
Number of cylinders (tracks), heads(sides), and sectors (CHS) uniquely identify the physical geomretry of the storage units on a disk
cylinders x heads x sectors x sector size = capacity 

looking at a hex view, see any point, translate to decimal, and find out where it is, chs numbers (comes up more in file system forensics, crucial in data recovery)

Logical block addresses (LBA) is the complete final answer of CHS which defines the unique sequential number to each data block

calculating disk capacity
 
<img width="680" height="398" alt="{99AF3408-75E2-4FC8-9491-AC0E3B1BB73A}" src="https://github.com/user-attachments/assets/117bb1d4-aadb-4dc1-b6ec-5b694dbbaa09" />

where does the data live?
Why more than one platter, more storage. as platters are added to the fixed space, the gaps decrease between each disk and they are more susceptible to vibrations and platter surface imperfections
trend has been to decrease number of platters by increasing area density on each 

Sectors, physical unit of hard drive data storage
a "Bucket" to store parts of a file into, typically 512 bytes in size and some additional for internal drive control
pcie cards can read the bytes (internal drive control) for diagnostic purposes, can check internal drive control/error codes and try to physically fix the problem 
new disks 1 sector = 4069 bytes
ID info, sector # and status (good/bad)
sync fields help the drive controller guide the read process
ECC - error correcting code that ensures data integrity
moving away from hard drives because it is known certain sectors that will fail
actuator arm does a windshield move, doesnt stop and wait for data, keeps moving and crossing tracks so that data is not stored as optimally as it could be, only whats available
defragging is considered optimizing - organizing files into sectors closer for more optimal performance 
have to wait for arm to be in correct spot to read data you need
bad sectors caused by excessive read/writes, certain viruses, sudden voltage surges (brown or blackout)
process of IDing bad sectors - defect mapping
modern HD have a pool of reserved sectors to pull from when one fails, spare sectoring, a reserve
When bad sectors are id'd they can not be easily seen by any OS, typically a hardware device such as a PC-3000 is required

SECTORS REVIEW - 
Physical storage container for data
Lives on tracks
Typically 512 bytes or 4096 bytes
Metadata info stored in each sector that helps hard drive functionality
sectors can fail 

<img width="609" height="376" alt="{1F4B8EE7-07A3-447A-935D-890C93E31496}" src="https://github.com/user-attachments/assets/b7a717d9-5232-43bd-8c0c-6c50b36fdf73" />

File fragmentation of HDD - Because hard disks are mechanical devices, they’re sensitive to shock, dropping, dust, moisture, and other environmental factors. Typical hard disk failures involve scratched platter surfaces, stuck or damaged heads, motor failure, and failed electronic circuitry.

SSDs 

Advantages over HDDs

Constant seek time, no issue with file fragmentation, no moving parts (i.e. not prone to mechanical failure, fast start up time, no motor noise), lighter in weight, low power

Disadvantages
Overwriting process is complicated/expensive (?)(Elaborate later)(Doesn't delete data just overwrites - read-erase-modify-write cycle) Cells have a limited life/cycles (wear leveling(?)) Data recovery issues, Data carving issues, Power faults can cause data loss or a bricked device

<img width="1050" height="670" alt="{E2D3B546-5260-4F09-8B00-C47B19038D6E}" src="https://github.com/user-attachments/assets/be7b4a5c-d2eb-4207-ad62-d62c02a37d59" />

<img width="967" height="672" alt="{00C4F3DA-5B64-499C-ABF7-A2955B8B1278}" src="https://github.com/user-attachments/assets/23148d14-7353-4d07-9adc-555f991a9dee" />

Erasing and Write Amplification:

Write is fast, but rewrite and overwrite involves additional erasing step. Entire blocks (not pages or sections) must be erased. When erasing data on an SSD, you must erase an entire block.

How to erase data on an SSD:

<img width="1063" height="618" alt="{51B3ECE0-A8C2-4126-BE63-B840BF9D2123}" src="https://github.com/user-attachments/assets/6bc3b461-dd1b-4cfe-99ac-d90c25916e74" />


