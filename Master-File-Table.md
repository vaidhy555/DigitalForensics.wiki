The Master File Table (MFT) is the heart of NTFS because it contains the information about
all files and directories. Every file and directory has at least one entry in the table, and the
entries by themselves are very simple. They are 1 KB in size, but only the first 42 bytes have
a defined purpose. The remaining bytes store attributes, which are small data structures that
have a very specific purpose. For example, one attribute is used to store the file's name, and
another is used to store the file's content.

This tool supports parsing of Standard Information (SI) attribute which provides information regarding timestamps, File Name (FN) attribute which provides information regarding file name and Data attribute which provides information regarding file size and its contents.