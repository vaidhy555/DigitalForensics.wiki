Welcome to the Digital Forensics wiki!

**NOTE: Currently supports Master Boot Record parsing **

Master Boot Record entries are used to identify details about a partition in a computer. These details are considered indispensable in the field of computer forensic investigation.
Master Boot Record occupies the first sector of the physical drive i.e. first 512 bytes. In order to parse user can upload either entire 512 bytes or the partition table entries starting from offset 446 to 509

This application automatically parses the binary file uploaded containing data of the first sector in a computer and then displays the results. The displayed results can also be exported to excel.

**Future release includes support for Volume Boot Record (VBR) and Directory Entries parsing.**


Do provide feedback regarding issues or improvements.
