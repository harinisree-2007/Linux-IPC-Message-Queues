# Linux-IPC-Message-Queues
Linux IPC-Message Queues

# AIM:
To write a C program that receives a message from message queue and display them

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux message queues API 

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## C program that receives a message from message queue and display them
SENDER:
```
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <string.h>

struct message {
    long type;
    char text[100];
};

int main()
{
    key_t key = ftok("msgfile", 65);
    int msgid = msgget(key, 0666 | IPC_CREAT);

    struct message msg;

    msg.type = 1;

    printf("Enter a message: ");
    fgets(msg.text, sizeof(msg.text), stdin);

    msgsnd(msgid, &msg, sizeof(msg.text), 0);

    printf("Message sent successfully!\n");

    return 0;
}

```


RECEIVER:
```
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct message {
    long type;
    char text[100];
};

int main()
{
    key_t key = ftok("msgfile", 65);
    int msgid = msgget(key, 0666 | IPC_CREAT);

    struct message msg;

    msgrcv(msgid, &msg, sizeof(msg.text), 1, 0);

    printf("Received message: %s\n", msg.text);

    msgctl(msgid, IPC_RMID, NULL);

    return 0;
}

```

## OUTPUT

<img width="1032" height="665" alt="image" src="https://github.com/user-attachments/assets/fcc1da13-518e-4c71-b7d3-acdb11a6a17d" />



# RESULT:
The programs are executed successfully.
