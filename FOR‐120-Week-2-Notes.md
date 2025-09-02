## Forensic Image Formats

Most common image formats used are: 

* Raw Images (dd)
> * Bit by bit copy from evidence source
> * Create same size of target data, 100 GB disk only using 10 GB, raw image will create 100 GB file
> * Contains no additional metadata information about the file itself,(name, size, timestamps, and other information in the image’s own inode)
> * Not Preferable in most forensic cases
> * Great if looking at something uncompressed
***
> Missing desired features such as:
> * Cryptographic hashing
> * Improved error handling 
> * Logging 
> * Compression/performance enhancements
> * Verification checking
> * Progress monitoring 
* EnCase EWF (E01)
> * Expert Witness Format (EWF) 
> * Proprietary format from EnCase
> * Supports many features such as metadata, compression, encryption, hashing, and split files.
> * Forensic file formats are sometimes called evidence containers

* FTK SMART
> * Also Proprietary format, sourced from AccessData
> * Supports features like metadata, compression, encryption, hashing, and split files. 
* The Advanced Forensics Format (AFF)
> * Includes all expected features of forensics format but implements additional encryption
> * Open sourced and extensible file format to store disk images and associated metadata


> <img width="608" height="212" alt="{CFCF9535-D327-4A87-90BA-C96ACF5862D7}" src="https://github.com/user-attachments/assets/dc94aee1-74b0-49da-9f37-07c5eb6b4fdb" />

***
 <img width="546" height="525" alt="{D6875072-36FF-4222-A463-AF2BFFE768B8}" src="https://github.com/user-attachments/assets/f0b71537-e258-41ae-ad11-c6be50ae4e49" />

Metadata Details:
> * To View in FTK Imager, File > Add Evidence, and change bottom side panel to Properties
> Types of Information Available:
> * Hashes
> * Drive geometry (Bytes/Sectors, Sector count
> * Timestamps
> * Case Info


E01 vs DD verification take E01

