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

View assigned interfaces with ```show interfaces```

### Setting Gateway

To set the gateway for the WAN interface, do:

```configure```

```set protocols static route 0.0.0.0/0 next-hop a.b.c.d``` where a.b.c.d is the gateway

```commit```

```save```

### DNS

To assign default DNS server, do:

```configure```

```set system name-server 10.0.17.2```

```commit```

```save```

![image](https://github.com/user-attachments/assets/33edb4e9-1200-4678-a9aa-165f7bd52a9c)

### NAT

To set up basic NAT:

```configure```

```set nat source rule ## description "(anything)"```

The number can be arbitrary, same with the description

```set nat source rule ## outbound-interface eth#```

```set nat source rule ## source address a.b.c.d/(netmask)```

```set nat source rule ## translation address masquerade```

```commit```

```save```

![403169936-e6acd81e-6c71-4020-bbb0-f4cbe6d972c0](https://github.com/user-attachments/assets/bf72bcfb-c11a-40e6-b7b5-dd7c32d499f2)

You can view information about the rule with ```show source nat rule ##```

![403170090-e1a6341a-f869-49c9-bba2-3412c0ed0513](https://github.com/user-attachments/assets/40b72ec2-f477-4fa5-9bc1-bd50cfa74f00)

### DNS Forwarding

To set up DNS forwarding, do:

```set service dns forwarding listen-address a.b.c.d```

```set service dns forwarding allow-from a.b.e.0/(netmask)```

```set service dns forwarding system```

```commit```

```save```

![403194935-6f9804ac-58b1-4525-a705-1b22ef6c4291](https://github.com/user-attachments/assets/37acf23d-c90d-410b-b9b2-bd914ed55d8c)
