**Part 3: Examine the ARP cache entries on the PC.**

After the ARP reply is received by the PC, the MAC Address to IPv4 address association is stored in cache memory on the PC. These entries will stay in memory for a short period of time (from 15 to 45 seconds), then, if they are not used within that time, they will be removed from cache.

a.     Open a command prompt window on the PC. At the prompt, enter arp –a and press enter.

C:\Users\Student> arp -a

 

Interface: 192.168.1.8 --- 0xb

  Internet Address      Physical Address      Type

  192.168.1.1           00-37-73-ea-b1-7a     dynamic

  192.168.1.9           90-4c-e5-be-15-63     dynamic

  192.168.1.13          a4-4e-31-ad-78-4c     dynamic

  224.0.0.5             01-00-5e-00-00-05     static

  224.0.0.6             01-00-5e-00-00-06     static

  224.0.0.22            01-00-5e-00-00-16     static

  224.0.0.252           01-00-5e-00-00-fc     static

  224.0.0.253           01-00-5e-00-00-fd     static

  239.255.255.250       01-00-5e-7f-ff-fa     static

  255.255.255.255       ff-ff-ff-ff-ff-ff     static

The output of the arp –a command displays the entries that are in the cache on the PC. In the example, the PC has entries for the default gateway (192.168.1.1) and for two PCs that are located on the same LAN (192.168.1.9 and 192.168.1.13).

Question:
What is the result of executing the arp –a command on your PC?

b.     The arp command on the Windows PC has another functionality. Enter arp /? at the command prompt and press enter. The arp command options enable you to view, add and remove ARP table entries if necessary.

Question:
Which option deletes an entry from the ARP cache?

What would be the result of issuing the arp –d * command?

Reflection
1.     What is a benefit of keeping ARP cache entries in memory on the source computer?
2.     If the destination IPv4 address is not located on the same network as the source host, what MAC address will be used as the destination target MAC address in the frame?