# Network Devices

- in order to understand how data flows through the internet, we first need to know which devices (and concepts) made that possible

1. Host

    - a host is any device that sends/recieves traffic (PC, web server, cloud resource, smart TV)

    - hosts are either a **client**, or a **server**
      - client: host that initiate requests
      - server: host that respond to requests

    - the same node can be a client and a server at the same time (respond to users, and talk to DB/file system)

2. IP Addresses

   - an `IP address` is the identity of each host

   - IP V4
     - each IP is a **32-bit** sequence devided into 4 parts (called `octets`)
     - each octet has **8-bits**, so it can have a value in range `[0 - 255]`

   - IP V6
     - TODO

3. Network

   - a network is what transports traffic between hosts. it it's a logical grouping of hosts

   - networks can contain other ones (`sub-nets`), and they can connect to other networks forming the **internet**

   - so the internet is simply a set of **interconnected networks**

4. Repeater

   - when sending data between distant hosts, it fades/decays in the way. and the destination host doesn't recieve the packets
   - a repeater's job is to repeat/re-generate the signal (wired/wireless), so it reaches the other side before fading

5. Hub

    - in a network, establishing a **wired connection** among all the hosts to connect each to the rest is complex and time consuming
    - hub solves this problem by acting as a center point in the network, all hosts are connected to it once. then it handles re-directions
    - this way introducing new node will only need to connect this node to the hub instead of the **X** existing nodes
    - hubs are multi-port repeaters, one downside is that every connected node recievces a copy of msgs sent to other nodes

6. Bridge

    - bridges are used to contain packets within networks.
    - a bridge knows in which part reside each host. it sets between 2 sets of hosts preventing packets from one side

---

## Readings

- IPs hierarchy and subnetting
