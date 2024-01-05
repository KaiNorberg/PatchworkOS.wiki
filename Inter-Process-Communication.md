### The following is not yet implemented.

***

## Pipes

In Patchwork, pipes are used for two types of one way communication, process to process communication and kernel to process communication (Message passing).

### Message passing

Messages can be passed from the kernel via the subscribe and pipe syscalls.

```c
int main()
{
    uint32_t pipeFd[2];
    pipe(pipeFd);

    subscribe(pipeFd[1], IRQ_KEYBOARD);

    while (1)
    {
        Event event;
        read(pipeFd[0], &event, sizeof(Event));
    }
    
    return 0;
}
```





