# File

It's a file.

# Directory

A directory stores files as expected, however if a directory is read from it will return a table describing the contents of the directory.

# Disks

Asym uses a disk accessing system inspired by DOS-like systems. However, instead of assigning disks a letter, they are assigned a name, thus a filepath may look like `disk:/folder/file`.

## Disk Directory

The `:` symbol is more than just for show, it represents the disk directory. What this means is that you can read from the disk directory by using just `:` which will return a table of the mounted disks. This solves an issue where you'd usually need some separate system to know what disks are available. Disks are treated as files within the disk directory, thus you can read from `disk:` to retrieve a table of information about the disk.
