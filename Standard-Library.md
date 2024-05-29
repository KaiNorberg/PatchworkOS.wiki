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

In Patchwork all IO is Synchronous but Non-Blocking, what this means is admittedly a bit vague. For example when reading from a disk or device, the process sees the kernel retrieving the data but is unaware of any block, only noticing a delay, this is the same behavior you'd have in typical operating systems. However, in devices or similar with no available data, it immediately returns 0 bytes read, without waiting for data to be available. This creates the illusion that the kernel never blocks. Blocking behavior can be implemented on top of this with poll(). This makes the system both simpler and more versatile.

### `fd_t open(const char* path)`
- **Description:** Returns a file descriptor to the opened file.
- **Example:** ```fd_t fd = open("home:/file.txt);```

### `uint64_t close(fd_t fd)`
- **Description:** Closes the file descriptor.
- **Example:** ```close(fd);```