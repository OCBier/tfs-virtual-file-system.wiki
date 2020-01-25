## Execution Instructions
The steps for executing the TFS Shell are as follows:
1. Open cmd, Bash, or whichever command processor you prefer.
2. Navigate to the `bin` directory.
3. Run `java tfs.TFSShell`.

At this point, you can choose from the commands below. Initially, you should execute `mkfs` to create a new file system and then `mount` in order to mount the file system. Then, execute any desired commands to create files or directories. 

## Shell Commands

**`help`**: Display a description of all available commands

### File system operations

**`exit`**: Shutdown file system and close the TFS shell.

**`mkfs`**: Make a file system – Make new partition control block (PCB) and File-access table (FAT) in the file system. Any existing file system will be destroyed. 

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

**`print "file_path" "position" "number"`**: Print `number` characters from `position` in the file at path `file_path`.

**`append "file_path"`** Enter input mode to append any number characters at the end of the file if such a file exists at `file_path`.

**`cp "source_file_path" "destination_directory"`**: Copy a file into `destination_direction` if it exists and the file at `source_file_path` does not exist under `destination_directory`.

**`rename "source_file_path" "destination_file_path"`**: Rename a file if `source_file_path` exists and `destination_file_path` does not exist.
