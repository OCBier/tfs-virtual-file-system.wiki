**********************************************************************************************************************

 Detailed package info about the TFS virtual disk file system. 
 
 This gives a good overview about what each package and class does. Consult source comments in each class for more details.

 **[1. tfs package](#tfs)**

 **[2. tfs.structures](#structures)** 

 **[3. tfs.exceptions](#exceptions)**
 
 **[4. tfs.testing](#testing)** 



*********************************************************************************************************************

<br/>
<br/>

## 1.  tfs package <a id="tfs"></a>
     
**Contains the main modules of the different layers that make up the TFS File System.**
	
**********************************************************************************************
	
### `tfs.TFSShell` 

This class makes all the functionality provided by TFSFileSystem API available as shell
commands. This allows a basic TFS file system to be created, modified and accessed.
	 
`TFSShell` follows a pretty simple approach. Commands from the user are taken as Strings
and the appropriate methods from the `TFSFileSystem` API are called. 
	 
If an error occurs or user enters an invalid command, the user is notified of the problem.
	
Note than when executing this program from the command line, the virtual disk file will
be created in the TFS\bin folder where the `tfs` package is found. However, if it is run
from an IDE, the virtual disk file will be created at the classpath for the project.
	
<br/>
 
### `tfs.TFSFileSystem`
	
Class provides an API for the `TFS` file system which uses a FAT allocation method. Contains methods 
for creating, mounting, unmounting, exiting, and opening a `TFS` file system. For the directory structre,
this API has methods for creating, viewing, and removing directories. It also has methods for opening 
and closing files, as well as reading from and writing to files.

The class manages many aspects of this file system. First, the `tfs_mkfs` method creates 
the PCB (Partition Control Block). This partition control block is represented by an instance 
of the class `PartitionControlBlock` which is defined in `tfs.structures.PartitionControlBlock`
class holds the `FileAccessTable`, which stores an array that is used to maintain the FAT.

See the comments in `tfs.structures.FileAccessTable` and the comments in
`tfs.structures.PartitionControlBlock` for more details.
	 
The functioning of `TFSFileSystem` is also supported by `tfs.TFSDiskInputOutput`, to create, access 
and manipulate blocks in the file which emulates the file system's storage space on a disk.
 
Directories in the file system are implemented by the `tfs.structures.Directory` class.
Each directory is managed as an instance of Directory.
This class manages the locations of files or directories using a doubly linked list.
This list stores instances of the `tfs.structures.FCB class`, which represents
directory entries. These entries hold all the attributes needed for a directory entry.
The Directory class gives convenient access to any and the ability to update any entries
in memory. It also provides a static method for creating an instance of Directory given
an array of the bytes, Directory.bytesToDir(). The main use for this method is in loading 
directories from disk. It is called in `tfs_load_dir()`.
`tfs.structures.Directory` also provides a method for creating an array of bytes of all 
entries in a directory, `getByteArr()`. This is useful for writing a directory from memory to disk, 
and is called in `tfs_store_dir`. 

See the comments in `Directory` class and `FCB` class for more info on how the class stores 
each directory entry.

In memory, `TFSFileSystem` keeps track of open files by using a file descriptor table.
The file descriptor table is managed as an object of the `tfs.structures.FDT` class. This class
keeps track of file name, location (starting block number), and size, as well as current 
position (offset) for every open file. Every time an entry is added(file opened),
a File Descriptor is returned for that file. This allows the entry to be updated
if file is moved or manipulated in other ways, or removed, when file is closed.
So this FDT essentially combines the functionality provided by an 
inode table, a system-wide open file table, and a traditional file descriptor table.
This class is implemented by using two arrays. 
The first array contains pointers to the FCB of each open file while the second
array contains corresponding offset data. The `tfs.structures.FDT` class also provides several
methods for adding and removing entries to the FDT, as well as a method for finding entries
and methods to check if the table is full or empty.
For debugging, a `toString()` method is also provided.

See documentation included in `tfs.structures.FDT` for more information on the implementation
of this class.
 
 
<br/>	

### `tfs.TFSDiskInputOutput`
	 
Class which defines a disk I/O API for the TFS. Used to create a file on disk which emulates a
physical disk partition.
	      
Class provides several static methods which allow the creation of the emulated disk, opening
of the disk for access, closing the disk to end the session, reading and writing blocks 
to disk, as well as a method for returning the size of the emulated disk.
   
     
<br/>	
<br/>	

## 2. tfs.structures package <a id="structures"></a>     

Provides support for the main tfs through several different file system structures.
**********************************************************************************************
<br/>
### `tfs.structures.Directory`
Manages a directory to be used in the file system, in memory. Uses a doubly linked linear list
to store directory entries (`tfs.structures.FCB` objects). The list is an instance of `LinkedList` and 
so it can use the methods implemented by this class from the List interface. 
 
Methods are provided to perform the various basic functions needed in a directory.
 
Directory entries are essentially stored as instances of the `tfs.structures.FCB` class. 
`FCB` overrides the equals() method so that directory
entries be compared using a specified attribute, in this case by their name. See the comments in 
`tfs.structures.FCB` class for more details.

<br/>

### `tfs.structures.FCB`

Class FCB represents a file control block. This structure manages several basic attributes of files
and directories.

Attributes are as follows. Shows order in which attributes are output in the byte array
via method getBytes():
        - byte[] File or directory name (Max 15 bytes)
	- byte isDirectory (1 byte)
	- int Starting block number(4 bytes)
	- int Total size in bytes (4 bytes)
	      
The above gives a constant size of 24 bytes, stored in integral constant FCB_Size.
Several methods are provided for accessing and modifying these data members. A method for converting
the FCB to an array of bytes is also provided, called getByteArr(), so that it can easily be stored to disk. 
FCB attributes will be stored in the byte array in the order shown above. This array has a fixed size. 
  
Finally, FCB overrides the Object equals method, so that FCB's can be compared.
FCB's are compared by their name in a non-case sensitive manner.

<br/>

### `tfs.structures.PartitionControlBlock`

Defines a PartitionControlBlock to be used in a file system which relies on a FAT.
 
Constructor creates a FAT using an instance of the FileAccessTable class, which is large
enough to manage all the logical blocks available in the system, given the number of blocks.
This value is given as an argument, as is the block size.
  
The class holds instance data which records the block size being used and the total number of
blocks = size of the FAT. Also, instance data for the root directory and the first
available block is held. The directory is an instance of the tfs.structures.Directory class.

Access and control over the FAT is provided by methods which call the appropriate methods
of FileAccessTable.
 
Methods to get the information stored in this PCB are also defined.

<br/>

### `tfs.structures.FileAccessTable`

Defines a File Access Table (FAT) to be used to keep track of the different blocks which make
up the files and directories stored in the file system.
 
A simple array is used to store the table. The size of the table is set when the object
is instantiated. This size should be the number of logical blocks the table will manage. So 
this is the number of blocks of disk space used in the file system, if the table will be 
used to manage the entire file system.
 
Each array INDEX corresponds to a block, and holds the value of the next block which makes
up a file or anything else stored in the file system. Free blocks are marked as 0. All 
entries are set to 0 initially.
  
Methods are provided to determine the total number of blocks represented by the table
change an entry, access an entry to determine next block, as well as to return a string 
representation of the table. Finally, a method is provided which returns a copy of the table.

<br/>

### `tfs.structures.FDT`
 Class maintains the File Descriptor Table for the TFS file system in memory. The goal
 is to keep track of every open file for the process. Essentially, the functionality of a iNode table and system-wide open file table is combined with that of a per-process  file descriptor table in this class.

The key way in which the FDT works is that it returns a file descriptor when an entry
is added. This allows that file's entry to be updated and removed easily.
 
The FDT is simply implemented using two arrays.
The first array holds copies of the File Control Block for each open file. This allows
file name, location (starting block number), and length in bytes to be stored for every open file.
The second array holds the current file pointer (position) for each entry. Indexes in the second
table correspond to FCB entries in the first table.

Several methods are provided for accessing and modifying entries in the two tables. This is to 
keep track of opening and closing operations for files in the system.

<br/>
<br/>

## 3. tfs.exceptions package <a id="exceptions"></a>
Represents different exceptions which may occur in the tfs. The
inheritance approach used here is extensible, so additional exception
classes can be added later.
**********************************************

### `tfs.exceptions.DirModException`
Class for representing exception which occurs when attempt is made
to modify a directory in an invalid way.

<br/>
<br/>

## 4. tfs.testing package <a id="testing"></a>
Contains driver classes to test the various entity and controller classes.
*****************************************************

### `tfs.testing.Driver_Directory`
Driver program to test the various methods provided by the tfs.structures.Directory class. 

<br/>

### `tfs.testing.Driver_FCB`
Driver program to test the tfs.structures.FCB class to make sure all methods work correctly.

<br/>

### `tfs.testing.Driver_FDT`
Driver program which tests the methods of the tfs.structures.FDT class. An FDT is created and populated with several FCB's and corresponding current offsets within each. The various methods
of the FDT class are then called.

<br/>

### `tfs.testing.Driver_TFSDiskInputOutput`
Basic test to make sure the TFSDiskInputOutput class correctly does its job of providing an
API for creating a file to emulate the disk and to enable writing and reading to this "disk.




