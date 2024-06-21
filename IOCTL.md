Ioctl calls are known for being confusing, as they do not provide any type safety, to mitigate this the following rules should be used when creating a new Ioctl request:

* All ioctl calls must have a corresponding struct.
* All ioctl structs must have the prefix `ioctl`.
* All ioctl requests must have the same name as the corresponding struct.
* All members of an ioctl struct that are treated as output must have the prefix `out`.
* Ioctl structs must not contain pointers.

Here is an example of these rules:

```c
typedef struct ioctl_win_receive
{
    nsec_t timeout;
    msg_t outType;
    uint8_t outData[MSG_MAX_DATA];
} ioctl_win_receive_t;

#define IOCTL_WIN_RECEIVE 0

ioctl(fd, IOCTL_WIN_RECEIVE, &receive, sizeof(ioctl_win_receive_t))
```

These rules limit the usability of Ioctl calls, however the increased ease of use makes it worth while. In such a case where it is not possible to implement an Ioctl using these rules a new system call should be created.