# Lab Synopsis
For this assignment, we will be creating cases for the Simple Investigation labs that come after this assignment. Please download the evidence [here](https://drive.google.com/file/d/1L1bTLzwnWyG0s6QrjNU9rcX449GhX-K4/view?usp=drive_link).

A portable case is a partial copy of a complete case database/file from a forensic tool. To create a portable case, you must first be able to create a normal case in the forensic tool. - Provided Lab Documentation

**Required Tools**

Magnet AXIOM, Autopsy
***

## TASK 1

Creating a case in Magnet Axiom

1. Open Magnet AXIOM Process and verify the license if need be. Create a new case
2. Enter case details as below and provide a screenshot
> <img width="809" height="425" alt="{A5BBD861-215B-456F-B1AB-C7CF3D61891F}" src="https://github.com/user-attachments/assets/2624e090-de0c-49c0-8a70-4d9f350f3578" />
3. Go to Evidence Sources, Computer > Windows > Load Evidence > Image > SimpleInvestigation.E01
4. Screenshot of the Table of sources
> <img width="1524" height="170" alt="{464F5C39-8F81-4ED6-BEA7-EDC81A97477A}" src="https://github.com/user-attachments/assets/ebb663b0-cb50-4b4d-b966-64e36e191371" />
5. Proceed with defaults and start analyzing the evidence (swap to another tool, this may take a while(Make sure artifacts are appearing))
6. Create portable case, file > create portable case > default template
7. What is the difference between using the default template and selecting all evidence in terms of what artifacts are selected?
8. Select the default template, and with the rest of the settings set to default, save the portable case on the D drive.
9. Opening the portable case (double-click the MFDB file) and provide a screenshot of the case.
10. Comparing the portable case to the original case you created, what features are you able/unable to access, what artifacts are unavailable in the portable case, etc?

## TASK 2

Creating a case in Autopsy

1. Open Autopsy, New case, 
> <img width="781" height="479" alt="{3A32966C-77DA-4942-BE78-898C8D4B5F78}" src="https://github.com/user-attachments/assets/be54bb1c-19ad-423f-a4da-dd7e401c3994" />
>
> <img width="783" height="460" alt="{5AA296FF-4955-467B-B9CA-5DF3F76AE12E}" src="https://github.com/user-attachments/assets/01683fcd-75e4-4346-890f-50f0e0fc1e25" />
2. Select defaults in Add Data Source, selecting the SimpleInvestigation.E01 file
3. Deselect the following ingest modules
> <img width="276" height="533" alt="{0773DCFE-A7C6-42B6-8364-EFAADDAB07B5}" src="https://github.com/user-attachments/assets/88fe163d-c0a0-45b2-a7b7-8137e2ca15d4" />
4. Next, analyzing the evidence (This portion takes time)
5. Bookmark 5 pieces of evidence allowing the yellow upside down triangle symbol to show up
6. Select generate report 
7. Change selection to Portable Case
8. By default, the “Bookmark” tagged results will be selected, as well as all Interesting Items. Select “Finish” to create a portable case.
9. Open the portable case and take a screenshot of all of the artifacts available.
10. Comparing the original case to the portable case, what artifacts are available/unavailable, are there any features that cannot be used, etc?
