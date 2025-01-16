VYOS is an open-source Linux-based operating system for routers and firewalls. It is controlled from a command-line interface. In this article, I will explain how to do some basic commands to implement basic functionality.

### Setting Hostname

```configure```

```set system host-name (hostname)```

```commit```

```save```

```exit```

![403147235-919b25ac-eb36-4606-8367-72f7bf8327d4](https://github.com/user-attachments/assets/b54cacb8-f5ab-46ed-8bf8-d6285c13a049)


### Assigning Interfaces

Set descriptions with...

```configure```

```set interfaces ethernet eth# description (...)```

```commit```

```save```

```exit```

Set interface addresses with...

```configure```

```set interfaces ethernet eth# address a.b.c.d/(netmask)```

```commit```

```save```

![image](https://github.com/user-attachments/assets/5e3f2b09-5739-4f70-9e54-6f49a2161dca)

### Setting gateway