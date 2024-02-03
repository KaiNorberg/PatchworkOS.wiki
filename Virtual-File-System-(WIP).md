## File

It's a file.

## Directory

A directory stores files as expected, however if a directory is read from it will return a table describing the contents of the directory.

## Disks

Asym employs a disk accessing system inspired by DOS-like systems. However, instead of assigning disks a letter, they are assigned a name, thus a filepath may look like _disk:/folder/file_.

The ":" symbol is more than just for show, it indicates to the VFS that it should access the disk directory to retrieve a disk, what this means is that the disks themselves are just files thus you can read from _disk:_ to retrieve a table of information about the disk. You can also read from just ":" to get a table describing the disks that are currently mounted. This solves an issue where usually you'd need some system separate from the file system to know what disks are available.