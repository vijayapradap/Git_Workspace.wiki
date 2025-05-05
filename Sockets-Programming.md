This tutorial serves as a foundational guide for understanding socket programming in C, focusing on TCP/IP protocols.([[CSD UOC](https://www.csd.uoc.gr/~hy556/material/tutorials/cs556-3rd-tutorial.pdf?utm_source=chatgpt.com)][1])

---

# 📘 Introduction to Sockets Programming in C using TCP/IP

## 📚 Overview

This tutorial provides an in-depth look at socket programming in C, emphasizing the TCP/IP protocol suite. It covers the fundamentals of computer networks, the distinctions between TCP and UDP, and offers practical examples of client-server communication using sockets.

## 🌐 Computer Networks Basics

* **Components**: Hosts, routers, and communication channels.
* **Hosts**: Run applications that communicate over the network.
* **Routers**: Forward information between networks.
* **Packets**: Sequences of bytes containing control information, such as destination addresses.
* **Protocols**: Agreements on the meaning, structure, and size of packets (e.g., HTTP).

## 🧱 Protocol Families - TCP/IP

* **TCP/IP Suite**: Provides end-to-end connectivity, specifying how data should be formatted, addressed, transmitted, routed, and received.
* **Layers**:

  * **Network Layer**: IP (Internet Protocol)
  * **Transport Layer**: TCP (Transmission Control Protocol) or UDP (User Datagram Protocol)
  * **Application Layer**: Protocols like FTP, SMTP, etc.

## 🧭 Internet Protocol (IP)

* **Datagram Service**: Packets are handled and delivered independently.
* **Best-Effort Protocol**: May lose, reorder, or duplicate packets.
* **Addressing**: Each packet must contain the IP address of its destination.

## 📌 IPv4 Addressing

* **Structure**: 32-bit addresses divided into four octets.
* **Classes**:

  * **Class A**: 0.0.0.0 to 127.255.255.255
  * **Class B**: 128.0.0.0 to 191.255.255.255
  * **Class C**: 192.0.0.0 to 223.255.255.255
  * **Class D**: 224.0.0.0 to 239.255.255.255 (Multicast)
  * **Class E**: 240.0.0.0 to 255.255.255.255 (Reserved)


## 🧵 Berkeley Sockets

* **Definition**: An abstraction through which applications may send and receive data.
* **Types**:

  * **Stream Sockets**: Use TCP for reliable communication.
  * **Datagram Sockets**: Use UDP for connectionless communication.
* **Identification**: Sockets are uniquely identified by an IP address, a protocol (TCP/UDP), and a port number.

## 🔄 TCP vs UDP

* **TCP (Transmission Control Protocol)**:

  * Reliable byte-stream channel.
  * Ensures in-order delivery without duplicates.
  * Connection-oriented and bidirectional.
* **UDP (User Datagram Protocol)**:

  * No acknowledgments or retransmissions.
  * Packets may arrive out of order or be duplicated.
  * Connectionless; each packet is sent independently.

| Feature              | TCP                               | UDP                              |
|---------------------|------------------------------------|----------------------------------|
| Connection          | Connection-oriented                | Connectionless                   |
| Reliability         | Reliable (acknowledgment, retries) | Unreliable (no guarantee)        |
| Data Ordering       | Maintains order                    | No guarantee of order            |
| Overhead            | Higher                             | Lower                            |
| Use Cases           | File transfer, HTTP                | Streaming, DNS                   |

---

## ⚙️ TCP vs UDP Function Calls

| Operation            | TCP                               | UDP                              |
|---------------------|------------------------------------|----------------------------------|
| Socket Creation      | `socket(AF_INET, SOCK_STREAM, 0)` | `socket(AF_INET, SOCK_DGRAM, 0)` |
| Bind                 | `bind()`                          | `bind()`                         |
| Listen               | `listen()`                        | —                                |
| Accept Connection    | `accept()`                        | —                                |
| Establish Connection | `connect()`                       | — (optional `connect()`)         |
| Send Data            | `send()`                          | `sendto()`                       |
| Receive Data         | `recv()`                          | `recvfrom()`                     |
| Close                | `close()`                         | `close()`                        |

---

## 🧵 Socket Programming APIs

### Common Structures

```c
struct sockaddr_in {
  short sin_family;       // AF_INET
  unsigned short sin_port;
  struct in_addr sin_addr;
  char sin_zero[8];
};
```

---

## 🧪 TCP Server Code (Simplified)

```c
int sockfd = socket(AF_INET, SOCK_STREAM, 0);
bind(sockfd, (struct sockaddr*)&serv_addr, sizeof(serv_addr));
listen(sockfd, 5);
int newsockfd = accept(sockfd, (struct sockaddr*)&cli_addr, &clilen);
recv(newsockfd, buffer, sizeof(buffer), 0);
send(newsockfd, buffer, sizeof(buffer), 0);
close(newsockfd);
close(sockfd);
```

---

## 🧪 TCP Client Code (Simplified)

```c
int sockfd = socket(AF_INET, SOCK_STREAM, 0);
connect(sockfd, (struct sockaddr*)&serv_addr, sizeof(serv_addr));
send(sockfd, buffer, sizeof(buffer), 0);
recv(sockfd, buffer, sizeof(buffer), 0);
close(sockfd);
```

---

## 🧪 UDP Server Example (Conceptual)

```c
int sockfd = socket(AF_INET, SOCK_DGRAM, 0);
bind(sockfd, (struct sockaddr*)&serv_addr, sizeof(serv_addr));
recvfrom(sockfd, buffer, sizeof(buffer), 0, (struct sockaddr*)&cli_addr, &cli_len);
sendto(sockfd, buffer, sizeof(buffer), 0, (struct sockaddr*)&cli_addr, cli_len);
close(sockfd);
```

---

## 🧪 UDP Client Example (Conceptual)

```c
int sockfd = socket(AF_INET, SOCK_DGRAM, 0);
sendto(sockfd, buffer, sizeof(buffer), 0, (struct sockaddr*)&serv_addr, sizeof(serv_addr));
recvfrom(sockfd, buffer, sizeof(buffer), 0, NULL, NULL);
close(sockfd);
```

---

## 🧩 Notes

- TCP is preferable when **data integrity** and **ordering** are critical.
- UDP is used for **low-latency** communication with **tolerance for loss**.
- Socket programming requires familiarity with `struct sockaddr_in`, `bind()`, `listen()`, `accept()` (TCP), and `sendto()/recvfrom()` (UDP).

# 📡 DHCP and the DORA Process

## 💡 What is DHCP?

**DHCP (Dynamic Host Configuration Protocol)** is a network management protocol used to dynamically assign IP addresses and other network configuration parameters (such as subnet mask, default gateway, DNS server) to devices on a network. This ensures that devices can communicate effectively without manual IP configuration.

---

## 🔄 DHCP DORA Process

The DORA process is the sequence of steps through which DHCP assigns an IP address to a client. DORA stands for:

| Step  | Message   | Description |
|-------|-----------|-------------|
| D     | **Discover** | The client broadcasts a message to locate available DHCP servers. |
| O     | **Offer**    | DHCP server responds with an available IP address and configuration options. |
| R     | **Request**  | Client requests to lease the IP address offered by one of the servers. |
| A     | **Acknowledge** | Server confirms and assigns the IP address to the client. |

---

## 🧪 Example of DORA Process

### Scenario

A laptop connects to a Wi-Fi network. Here's how DHCP assigns an IP:

1. **Discover**:
   - The laptop sends a **DHCPDISCOVER** broadcast to locate DHCP servers.

2. **Offer**:
   - A DHCP server replies with a **DHCPOFFER** that includes:
     - Offered IP: `192.168.1.10`
     - Subnet Mask: `255.255.255.0`
     - Gateway: `192.168.1.1`
     - Lease Time: `24 hours`

3. **Request**:
   - The laptop sends a **DHCPREQUEST** message indicating it wants the offered IP.

4. **Acknowledge**:
   - The server sends a **DHCPACK** message confirming the lease of `192.168.1.10`.

---

## 📌 DHCP Ports

- **Client to Server**: UDP port 67
- **Server to Client**: UDP port 68

---

## ✅ Key Points

- DHCP simplifies network management.
- IP addresses are leased temporarily.
- Helps prevent IP conflicts.
- Uses the **DORA** process for dynamic allocation.

---