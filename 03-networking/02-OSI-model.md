# OSI Model

- networking's purpose is to allow hosts to share data with each other

- as any thing, there are must be rules to follow, the OSI model represent networking rules in **7 layers**

```text
7. Application Layer (highest level)
6. Presentation Layer
5. Session Layer
4. Transport Layer
3. Network Layer
2. Data Link Layer
1. Physical Layer (lowest level, `cables`)
```

1. Physical Layer

    - the lowest layer, responsible for transporting bits/light pulses between hosts
    - L1 devices & tools: ethernet, fiber, repeater, hub

    > WIFI technology are L1 & L2

2. Data Link Layer

    - interacts with physical layer (recieve/put pits from/on the wire)
    - responsible for hop-to-hub communication (`host - router - router - host`, `host - switch - host`)
    - usually pluggable/embedded devices
    - L2 devices & tools: NIC card, usb modem, switch
    - in layer 2, communication is done using `MAC addresses`
      - 48 bits, represented as 12 hex digits

3. Network Layer

    - responsilbe for end-to-end communication
    - L3 devices & tools: routers, anything with IP
    - in layer 3, communication is done using `IP addresses`
    - IP & MAC addresses are linked using `ARP protocol` (address resolution protocol)

    > why do we need both MAC & IP ? IPs determine the communication endpoints, intermediate steps (hop-to-hop) communication changes along the path between any pair of nodes (src & dest MACs)

4. Transport Layer

    - responsilbe for service-to-service communication
    - L4 protocols & tools: TCP, UDP
    - in layer 4, communication is done using `Ports` ranging within (0 - 65535)
    - servers listen to request on specific ports (3000, 8080)
    - clients (browsers) select random port for each connection

5. Session (and layers `6 Presentation`, `7 Application`)

    - those 3 layers have no great distinctions
    - in IP/TCP model those 3 layers are merged into a single application layer
    - this layer handles encryption, decryption, hashing, some security rules
    - at layer 4, we add tcp data to the data forming a **segment**
    - at layer 3, we add ip data forming a **packet**
    - at layer 3, we add ip data forming a **frame**

---

## Questions

- describe what is needed to transmitt packets between 2 hosts that are
  1. on the same network
  2. on different networks

- when opening different pages of the same site in different browser tabs, does each has a port?

---

## Readings

- why do routers have MAC addresses

- do we still need MAC addresses when working with IPv6
