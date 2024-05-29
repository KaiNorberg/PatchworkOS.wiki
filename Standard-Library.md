## Extensions

The standard library of patchwork is an extension of the C standard library, in the same way the POSIX standard library is an extension of the C standard library. Note that just because a function shares a name with one from the POSIX standard library does not mean it is identical.

## Misc

### `#define ERR`
- **Description:** The value returned by functions to indicate an error.
- **Example:** ```if (open("home:/file.txt) == ERR)```

### `typedef * fd_t`
- **Description:** Type used to represent file descriptors.
- **Example:** ```fd_t fd = open("home:/file.txt);```

## sys/io.h

In Patchwork all IO is Synchronous but Non-Blocking, what this means is that from the perspective of a process it never blocks, it just retrieves the data and returns even if retrieving the data requires the process to block. Imagine that a process is reading from a disk from the perspective of the process the kernel just reads the data from the disk and then returns, the process is not aware of the block. But let's say a process reads from a keyboard or other device and no data is available, then it also won't block, it will just return that 0 bytes were read. This creates the illusion that the kernel never blocks, and of course blocking behavior can be implemented on top of this with poll().

### `fd_t open(const char* path)`
- **Description:** Returns a file descriptor to the opened file.
- **Example:** ```fd_t fd = open("home:/file.txt);```

### `uint64_t close(fd_t fd)`
- **Description:** Closes the file descriptor.
- **Example:** ```close(fd);```