Disk images cannot be opened like traditional files, hence you can only access it either using a forensic tool to analyze its contents or mount the image to view its contents in a file-system view

Mounting enables you to view the image a virtual disk drive

Mounting is a process in which the operating system makes files and directories on a storage device available to access via the computer's file system

unmounting is the opposite process of mounting where the operating system cuts off all access to files and directories on the mount point

mounting usually views the forensic image in read only mode to guarantee integrity

many tools allow mounting with writing mode and allow you to make modifications to the image file

these modifications may be saved to the original image or to a cache file to retain the image integrity

Why do we need mounting?

in some cases it is preferable to mount a forensic image file to view and interact with its data using the file system, making it easier to:

Run a third party application like antivirus

view files via native applications, browsing using windows explorer the same way a user did

easily copy files from the mounted image to your machine

no need to analyze unallocated space

run parsing scripts and searches from windows or linux

Self reading - 

The data is stored in your computer in specific structured file formats, formats being defined by the used file system

to interpret data properly, the computer should be able to recognize and read this format as if the computer does not recognize the format it will return errors

also forcing your computer to work with corrupted or unrecognized formats will cause it to write data incorrectly, possibly rendering unrecoverable all the files stored on the media

mounting ensures that your computer recognizes the media's format, if your computer cannot recognize that format, the device cannot be mounted

when media is successfully mounted, your computer incorporates the media's file system into your local file system and creates a mount point, a locally available link through which you access the external device