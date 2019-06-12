Welcome to the Digital Forensics wiki!

**NOTE: Currently supports Master Boot Record parsing and Directory Entry Parsing**

## Master Boot Record
Master Boot Record entries are used to identify details about a partition in a computer. These details are considered indispensable in the field of computer forensic investigation.
Master Boot Record occupies the first sector of the physical drive i.e. first 512 bytes. In order to parse user can upload either entire 512 bytes or the partition table entries starting from offset 446 to 509

This application automatically parses the binary file uploaded containing data of the first sector in a computer and then displays the results. The displayed results can also be exported to excel.

## Directory Entries
Directory Entries provide information about file name, file size, file creation time, file access time and file modified time and starting cluster address. This application parses these records and then displays the results. The displayed results can also be exported to excel.
Note: All timestamps are in hexadecimal which needs to be converted to MS-DOS 32 bit timestamp

**Future release includes support for Volume Boot Record (VBR) and Master File Table (MFT)**


Do provide feedback regarding issues or improvements.
