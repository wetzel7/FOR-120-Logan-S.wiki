# Lab Synopsis
You work in a digital forensic firm and you received a hard disk drive for a suspect. 
We know that the suspect has hidden a file in the disk since the suspect was talking to a friend and said “I will save the file in my new disk and send it to you”. Your manager asked you to find that file.
To finish the investigation, you need to perform the following: - Provided Lab Documentation

***

## STEPS:

1. Attach the VHD as Read only in Disk Management Software

2. Create a physical dd image of the disk with fragments of 50 mb

3. Create a logical dd image with fragments of 50 mb for every partition on the drive (2 partitions)

4. Search for the hidden file and provide a screenshot of the hidden file after carving it out

5. Using https://www.garykessler.net/library/file_sigs_GCK_latest.html search for headers relating to files that may be prevalent in the data, it was a png

6. check the hash using something similar to hashcalc or other