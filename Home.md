## Welcome to the Digital Forensics wiki!

**NOTE: Currently supports automated parsing of Master Boot Record, Directory Entry (FAT), Volume Boot Record(FAT12/FAT16/FAT32/NTFS) and Master File Table (SI, FN and Data attributes)**

Windows Forensic Parser is a stand-alone tool developed with a motive to save the Forensic Examiners from the pain of manual parsing. This tool supports the automated parsing of files containing information about Master Boot Record, Directory Entries and Volume Boot Record.

Analysis of MBR, VBR and Directory Entry is an indispensable process for any forensic investigation. These analyses are linked together as explained below.
* The analysis of the first sector of the disk (MBR) provides information about the partition tables and also provides an indication whether a partition is bootable or not.
### FAT FILE SYSTEMS
* The analysis of the first sector of the partition (VBR) provides information about the 'File System' of the partition, partition size, sectors per cluster, bytes per sector, volume label, and root directory entries/location.
* The information obtained by parsing VBR can be helpful in locating 'Root Directory Entries' and 'File Allocation Table'.
* The analysis of Directory Entries provides information regarding file metadata including name, size, starting cluster address and so on.

### NTFS FILE SYSTEMS
* The analysis of the first sector of the partition (VBR) provides information about the 'File System' of the partition, partition size, sectors per cluster, bytes per sector, volume serial number, Master File Table location and size of MFT record.
* Analysis of records in Master File Table (MFT) provides information about file metadata and displays file contents if it is a resident file or gives locations of the cluster if it is a non-resident file.

Do provide feedback regarding issues or improvements.
