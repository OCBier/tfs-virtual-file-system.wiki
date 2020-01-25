## Execution Instructions


## Shell Commands

### File system operations

**`exit`**: Shutdown file system and close the TFS shell.

**`mkfs`**: Make a file system – Make new partition control block (PCB) and File-access table (FAT) in the file system.

**`mount`**: Mount a file system – Copy PCB and FAT in the file system into the main memory.

**`sync`**: Synchronize the file system – Copy PCB and FAT in the main memory back to the file system on the disk.

**`prrfs`**: Print PCB and FAT in the file system.

**`prmfs`**: Print PCB and FAT in the main memory.

### Directory operations

**`mkdir "dir_name"`**: Make a directory if it does not exist.

**`rmdir "dir_name"`**: Remove a directory if it is empty.

**`ls "dir_name"`**: List file or directory names in the directory, with size and type for each.

### File operations

**`create "file_path"`**: Create an empty file at the specified path if no such file exists.

**`rm "file_path"`**: Remove a file if such a file exists at the specified path.

**print file position number
- Print number characters from the position in the file file
$ append file number
- Append any number characters at the end of the file if it exits
$ cp source_file destination_directory
- Copy a file into a directory if they exit and source_file does not exist under destination_directory
$ rename source_file destination_file
- Rename a file if source_file exists and destination_file does not exit
