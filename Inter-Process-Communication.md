### The following is not yet implemented. Instead, think of it as a guide for how I wish to implement IPC.

***

## Pipes

In Patchwork, pipes are used for two types of one way communication, process to process communication and kernel to process communication (Message passing).

### Message passing (Undecided)

The equivalent of message passing is done via the [kpipe]() syscall.

```c
int main()
{
    FILE* kernelPipe = sys_kpipe(...);

    while (1)
    {
        Event event;
        sys_read(kernelPipe, &event, sizeof(Event));

        //Do stuff...
    }
    
    return 0;
}
```





