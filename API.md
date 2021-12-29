`void mksfs(int fresh)`

Formats the disk emulator virtual disk, and creates the simple file system \
instance on it.

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fresh (bool): create file system from scratch (reset). 1 for new disk, 0 to load existing.
___


`int sfs_getnextfilename(char* fname)` 

Find next directory file. Used to loop through files in directory.\
Return non-zero if new file was saved in fname. 

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fname  (char*): buffer to save file name in\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;success (bool): Whether file name was saved (vs. reached end of directory)
___

`int sfs_getfilesize(const char* path)`

Return the size of a file.

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;path (char*): Path of file to find size of\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;size   (int): Size of the file, in bytes
___

`int sfs_mkdir(char* name)`

Create a subdirectory in the currently loaded directory with the given name. Error if name is already taken.

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name (char*): Name of new subdirectory to create\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;success (int): 0 if succesful, negative if error
___

`int sfs_loaddir(char* name)`

Load subdirectory of given name into cache, future file calls will affect this directory.\
Only takes one subdirectory at a time, and does not accept absolute paths, only relative.

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name (char*): Name of new subdirectory to load, or ".." to load parent\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;success (int): 0 if succesful, negative if error

___

`int sfs_fopen(char* name)`

Open a file (load iNode to cache) and return index of file descriptor table entry.\
If a file does not exist, it will be created with size 0.\
File by default opens with the write pointer at the end of the file (writes will append).

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name (char*): Name of file to open\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fileID (int): File descriptor table index of the opened file (negative on error)
___


`int sfs_fclose(int fileID)`

Close a file, removing it from the file descriptor table.

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fileID  (int): Index of file descriptor table entry to remove\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;success (int): 0 if succesful, negative if error
___


`int sfs_fwrite(int fileID, const char* buf, int length)`

Write to an opened file (at the current location of the read/write pointer).

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fileID   (int): File index in file descriptor table\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;buffer (char*): Buffer of data to be written\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;length   (int): Number of bytes to write (size of buffer)\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;length   (int): Number of bytes written
___


`int sfs_fdelete(int fileID, int length)`

Delete data from an opened file (data just before the current location of the read/write pointer).

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fileID   (int): File index in file descriptor table\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;length   (int): Number of bytes to delete\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;length   (int): Number of bytes deleted
___


`int sfs_fread(int fileID, char* buf, int length)`

Read an opened file (at the current location of the read/write pointer).

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fileID   (int): File index in file descriptor table\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;buffer (char*): Buffer to save read data within\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;length   (int): Number of bytes to read\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;length   (int): Number of bytes read
___


`int sfs_fseek(int fileID, int loc)`

Move read/write pointer to the given location.

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fileID  (int): File index in file descriptor table\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;loc     (int): Location to move read/write pointer to (byte location)\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;success (int): 0 if succesful, negative if error
___


`int sfs_remove(char* file)`

Delete a file or directory from the current SFS directory.

Parameters:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file (char*): Name of file to be deleted\
Return:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;success (int): 0 if succesful, negative if error