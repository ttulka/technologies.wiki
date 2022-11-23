- [TCP/IP Protocol Suite](#tcp-ip-protocol-suite)
  * [Protocols](#protocols)
  * [Internet Administration](#internet-administration)
  * [The OSI model](#the-osi-model)
    + [Physical Layer](#physical-layer)
      - [Routers](#routers)
    + [Data Link Layer](#data-link-layer)
    + [Network Layer](#network-layer)
    + [Transport Layer](#transport-layer)
    + [Session Layer (not in TCP/IP)](#session-layer--not-in-tcp-ip-)
    + [Presentation Layer (not in TCP/IP)](#presentation-layer--not-in-tcp-ip-)
- [TCP/IP Protocol Suite](#tcp-ip-protocol-suite-1)
    + [Physical Layer](#physical-layer-1)
    + [Data Link Layer](#data-link-layer-1)
    + [Network Layer](#network-layer-1)
    + [Transport Layer](#transport-layer-1)
      - [ICANN Ranges](#icann-ranges)
      - [Socket Addresses](#socket-addresses)
      - [Multiplexing and Demultiplexing](#multiplexing-and-demultiplexing)
      - [Connectionless and Connection-Oriented Services](#connectionless-and-connection-oriented-services)
      - [User Datagram Protocol (UDP)](#user-datagram-protocol--udp-)
      - [Transmission Control Protocol (TCP)](#transmission-control-protocol--tcp-)
        * [Error control](#error-control)
        * [Congestion detection](#congestion-detection)
      - [Stream Control Transmission Protocol (SCTP)](#stream-control-transmission-protocol--sctp-)
    + [Application Layer](#application-layer)
      - [Socket Interfaces](#socket-interfaces)
      - [Dynamic Host Configuration Protocol (DHCP)](#dynamic-host-configuration-protocol--dhcp-)
      - [TELNET](#telnet)
      - [Secure Shell (SSH)](#secure-shell--ssh-)
      - [File Transfer Protocol (FTP)](#file-transfer-protocol--ftp-)
      - [HTTP](#http)
        * [Methods](#methods)
        * [Request Header Names](#request-header-names)
        * [Response Header Names](#response-header-names)
        * [Persistent Connection](#persistent-connection)
      - [E-mail](#e-mail)
        * [Simple Mail Transfer Protocol (SMTP)](#simple-mail-transfer-protocol--smtp-)
        * [Post Office Protocol, v3 (POP3)](#post-office-protocol--v3--pop3-)
        * [Internet Mail Access Protocol, v4 (IMAP4)](#internet-mail-access-protocol--v4--imap4-)
        * [MINE](#mine)
  * [Addressing](#addressing)
    + [Ports](#ports)
  * [IP Address v4](#ip-address-v4)
    + [All-Zeros Address](#all-zeros-address)
    + [All-Ones Address: Limited Broadcast Address](#all-ones-address--limited-broadcast-address)
    + [Loopback Addresses](#loopback-addresses)
    + [Private Addresses](#private-addresses)
    + [Multicast Addresses](#multicast-addresses)
    + [Network Address](#network-address)
    + [Direct Broadcast Address](#direct-broadcast-address)
  * [Network Address Translation (NAT)](#network-address-translation--nat-)
    + [Address Translation](#address-translation)
  * [Internet Protocol Version 4 (IPv4)](#internet-protocol-version-4--ipv4-)
    + [Fragmentation](#fragmentation)
  * [Internet Protocol Version 6 (IPv6)](#internet-protocol-version-6--ipv6-)
    + [Address Types](#address-types)
      - [Broadcasting and Multicasting](#broadcasting-and-multicasting)
    + [Assigned and Reserved Blocks](#assigned-and-reserved-blocks)
    + [Extension Headers](#extension-headers)
    + [Tunneling](#tunneling)
    + [Header Translation](#header-translation)
  * [Address Resolution Protocol (ARP)](#address-resolution-protocol--arp-)
  * [Internet Control Message Protocol (ICMP)](#internet-control-message-protocol--icmp-)
  * [Mobile IP](#mobile-ip)
  * [Multicasting](#multicasting)
- [References](#references)

## TCP/IP Protocol Suite

**Backbone ISPs** provide connectivity between the end users.
- backbone networks are connected by complex switching,
- stations (normally run by a third party) called **network access points (NAPs)**,
- created and maintained by specialized companies.

### Protocols
**Protocol** is a set of rules that governs communication.
- defines _what_, _how_ and _when_ is communicated,
- key elements: _syntax_, _semantics_, and _timing_.

**Syntax** refers to the structure of the data, meaning the order in which they are presented.

**Semantics** refers to the meaning of each section of bits.

**Timing** is _when_ data should be sent, and _how fast_ it can be sent.

### Internet Administration
The **Internet Society (ISOC)** is an international, nonprofit organization to provide support for the Internet standards process.

The **Internet Architecture Board (IAB)** is the technical advisor to the ISOC. The main purposes of the IAB are to oversee the continuing development of the TCP/IP Protocol Suite and to serve in a technical advisory capacity to research members of the Internet community.

The **Internet Engineering Task Force (IETF)** is a forum of working groups managed by the Internet Engineering Steering Group (IESG). IETF is responsible for identifying operational problems and proposing solutions to these problems, also develops and reviews specifications intended as Internet standards.

The **Internet Research Task Force (IRTF)** is a forum of working groups managed by the Internet Research Steering Group (IRSG). IRTF focuses on long-term research topics related to Internet protocols, applications, architecture, and technology.

The **Internet Assigned Numbers Authority (IANA)**, supported by the U.S. government, was responsible for the management of Internet domain names and addresses until October 1998. At that time the **Internet Corporation for Assigned Names and Numbers (ICANN)**, a private nonprofit corporation managed by an international board, assumed IANA operations.

The **Network Information Center (NIC)** is responsible for collecting and distributing information about TCP/IP protocols.

### The OSI model
The OSI model is composed of seven ordered layers: physical (layer 1), data link (layer 2), network (layer 3), transport (layer 4), session (layer 5), presentation (layer 6), and application (layer 7).

**Encapsulation**: Data part of a packet at level N is carrying the whole packet (data and overhead) from level N + 1.

![OSI Model](https://raw.githubusercontent.com/ttulka/programming/master/asserts/osi-model.png)

#### Physical Layer
The physical layer coordinates the functions required to carry a bit stream over a physical medium.
- responsible for moving individual bits from one node to the next,
- deals with the mechanical and electrical specifications of the interface and transmission media,
- defines the procedures and functions that physical devices nd interfaces have to perform for transmission to occur.

Concerned with the following:
- **physical characteristics** of interfaces and media,
- **representation of bits** (how 0s and 1s are changed to signals),
- **data rate** (the number of bits sent each second),
- **synchronization of bits**,
- **line configuration** (connection of devices to the media),
- **physical topology** (how devices are connected to make a network: mesh, star, ring, bus),
- **transmission mode** (simplex, half-duplex, full-duplex).

**Repeater** is a device that operates only in the physical layer. Signals that carry information within a network can travel a fixed distance before attenuation endangers the integrity of the data. A repeater receives a signal and, before it becomes too weak or corrupted, regenerates and retimes the original bit pattern. The repeater then sends the refreshed signal.
- a repeater forwards every bit; it has no filtering capability.

In a star topology, a repeater is a multiport device, often called a **hub**, that can be used to serve as the connecting point and at the same time function as a repeater.

**Bridge** operates in both the physical and the data link layers. As a physical-layer device, it regenerates the signal it receives. As a data link layer device, the bridge can check the MAC addresses (source and destination) contained in the frame.
- a bridge has a table used in filtering decisions,
- a bridge does not change the physical (MAC) addresses in a frame.

**Two-layer switch** performs at the physical and data link layer; it is a sophisticated bridge with faster for-
warding capability.

##### Routers
A **router** is a three-layer device; it operates in the physical, data link, and network layers. As a physical layer device, it regenerates the signal it receives. As a data link layer device, the router checks the physical addresses (source and destination) contained in the packet. As a network layer device, a router checks the network layer addresses (addresses in the IP layer). 
- bridges change collision domains, but routers limit broadcast domains,
- two networks (LANs or WANs) connected by a router become an internetwork or an internet.

A repeater or a bridge connects segments of a LAN.
A router connects independent LANs or WANs to create an internetwork (internet).

Packets pass through physical networks to reach these hosts and routers.
At the physical level, the hosts and routers are recognized by their physical addresses. 
A physical address is a local address. Its jurisdiction is a local network. It should be unique locally, but not necessarily universally. It is called a physical address because it is usually (but not always) implemented in hardware. Examples of physical addresses are 48-bit MAC addresses in the Ethernet protocol, which are imprinted on the NIC installed in the host or router.

#### Data Link Layer
The data link layer transforms the physical layer, a raw transmission facility, to a reliable link. It makes the physical layer appear error-free to the upper layer (network layer).
- **framing** (divides the stream of bits received from the network layer into manageable data units called frames),
- **physical addressing**,
- **flow control**,
- **error control**,
- **access control**.

#### Network Layer
The network layer is responsible for the source-to-destination delivery of a packet, possibly across multiple networks (links).
- **logical addressing**,
- **routing**.

If two systems are connected to the same link, there is usually no need for a network layer. However, if the two systems are attached to different networks (links) with connecting devices between the networks (links), there is often a need for the network layer to accomplish source-to-destination delivery.

The network layer in the Internet today is a **packet-switched** network. In this type of network, a message from the upper layer is divided into manageable packets and each packet is sent through the network. The packets are assembled at the destination.

#### Transport Layer
The transport layer is responsible for **process-to-process delivery** of the entire message. A process is an application program running on the host.
- **service-point addressing**,
- **segmentation and reassembly**,
- **connection control**,
- **flow control**,
- **error control**.

#### Session Layer (not in TCP/IP)
The session layer is the network dialog controller. It establishes, maintains, and synchronizes the interaction between communicating systems.

#### Presentation Layer (not in TCP/IP)
The processes (running programs) in two systems are usually exchanging information in the form of character strings, numbers, and so on. The information should be changed to bit streams before being transmitted. Because different computers use different encoding systems, the presentation layer is responsible for interoperability between these different encoding methods.
- syntax and semantics of the information exchanged between two systems.

## TCP/IP Protocol Suite
The application layer in the suite is usually considered to be the combination of three layers in the OSI model (session, presentation, and application).

![TCP/IP Model](https://raw.githubusercontent.com/ttulka/programming/master/asserts/tcp-ip-suite.png)

**Link** is a network that allows a set of computers to communicate with each other.

#### Physical Layer
TCP/IP does not define any specific protocol for the physical layer. It supports all of the standard and proprietary protocols. 
- communication is between two hops or nodes, either a computer or router, 
- the unit of communication is a single **bit**.

#### Data Link Layer
TCP/IP does not define any specific protocol for the data link layer either. It supports all of the standard and proprietary protocols.
- two nodes communicate logically at the data link layer, not physically,
- unit of communication however, is a packet called a **frame**.

A frame is a packet that encapsulates the data received from the network layer with an added header and sometimes a trailer. The head, among other communication information, includes the source and destination of frame.

#### Network Layer
The network layer is responsible for communication at the computer level (host-to-host communication). A network layer protocol can deliver the message only to the destination computer.

The **Internet Protocol (IP)** is the transmission mechanism used by the TCP/IP protocols. 
- IP transports data in packets called **datagrams**, each of which is transported separately. 

Datagrams can travel along different routes and can arrive out of sequence or be duplicated. IP does not keep track of the routes and has no facility for reordering datagrams once they arrive at their destination.

#### Transport Layer
A transport layer protocol is responsible for delivery of the message to the appropriate process.

The local host and the remote host are defined using IP addresses. To define the processes, we need second identifiers called port numbers (integers between 0 and 65,535).

The network layer sends individual datagrams from computer A to computer B; the transport layer is responsible for **delivering the whole message**, which is called a **segment**, a user datagram, or a packet, from A to B. 
- a segment may consist of a few or tens of datagrams.

The segments need to be broken into datagrams and each datagram has to be delivered to the network layer for transmission.

The transport layer is represented in the TCP/IP suite by two protocols: **User Datagram Protocol (UDP)** and **Transmission Control Protocol (TCP)** and *Stream Control Transmission Protocol (SCTP)**.

The client program defines itself with a port number, called the **ephemeral port number**. The word ephemeral means short lived and is used because the life of a client is normally short.

##### ICANN Ranges
ICANN has divided the port numbers into three ranges: well-known, registered, and dynamic (or private).
- **Well-known ports** ranging from 0 to 1,023 are assigned and controlled by ICANN.
- **Registered ports** ranging from 1,024 to 49,151 are not assigned or controlled by ICANN.
- **Dynamic ports** ranging from 49,152 to 65,535 are neither controlled nor registered (the original recommendation
was that the ephemeral port numbers for clients be chosen from this range).

##### Socket Addresses
The combination of an IP address and a port number is called a **socket address**.
- Part of the network-layer packet header and the transport-layer packet header. 
- The first header contains the IP addresses; the second header contains the port numbers.

##### Multiplexing and Demultiplexing
Whenever an entity accepts items from more than one source, it is referred to as **multiplexing** (many to one); whenever an entity delivers items to more than one source, it is referred to as **demultiplexing** (one to many). 
- The transport layer at the source performs multiplexing; 
- the transport layer at the destination performs demultiplexing.

##### Connectionless and Connection-Oriented Services
In a **connectionless** service, the source process (application program) needs to divide its message into chunks of data of the size acceptable by the transport layer and deliver them to the transport layer one by one. The transport layer treats each chunk as a single unit without any relation between the chunks.
- No flow control, error control, or congestion control can be effectively implemented in a connectionless service.

In a **connection-oriented** service, the client and the server first need to establish a connection between themselves.The data exchange can only happen after the connection establishment. After data exchange, the connection needs to be teared down.

At the transport layer, connection-oriented service involves only the two hosts; the service is end to end. This means that we should be able to make a connection-oriented protocol over either a connectionless or connection-oriented protocol.

##### User Datagram Protocol (UDP)
UDP is a connectionless, unreliable transport protocol. It does not add anything to the services of IP except for providing process-to-process communication instead of host-to-host communication.
- Requires little overhead and offers fast delivery.
- UDP packet is called a user datagram.
- No flow control mechanism and there is no acknowledgment for received packets,
- provides error control to some extent (if UDP detects an error in the received packet, it silently drops it; checksum).
- Suitable for a process that requires simple request-response communication with little concern for flow and error control,
- normally used for real-time applications that cannot tolerate uneven delay between sections of a received message.

When the IP software delivers the UDP user datagram to the UDP layer, it has already dropped the IP header.

##### Transmission Control Protocol (TCP)
TCP is a connection-oriented protocol.
- A virtual connection, not a physical connection.
- A packet in TCP is called a segment.
- The use of the checksum in TCP is mandatory.

The connection establishment in TCP is called **three-way handshaking**.

![TCP state transition diagram](https://raw.githubusercontent.com/ttulka/programming/master/asserts/tcp-state-diagram.png)

The TCP segment is encapsulated in an IP datagram and can be sent out of order, or lost, or corrupted, and then resent. Each may be routed over a different path to reach the destination. There is no physical connection. TCP creates a stream-oriented environment in which it accepts the responsibility of delivering the bytes in order to the other site.

TCP, unlike UDP, is a stream-oriented protocol. In UDP, a process sends messages with predefined boundaries to UDP for delivery. UDP adds its own header to each of these messages and delivers it to IP for transmission. Each message from the process is called a user datagram, and becomes, eventually, one IP datagram. Neither IP nor UDP recognizes any relationship between the datagrams.

TCP offers full-duplex service, where data can flow in both directions at the same time.

TCP is a reliable transport protocol. It uses an acknowledgment mechanism to check the safe and sound arrival of data.

TCP, on the other hand, allows the sending process to deliver data as a stream of bytes and allows the receiving process to obtain data as a stream of bytes. TCP creates an environment in which the two processes seem to be connected by an imaginary “tube” that carries their bytes across the Internet.

Because the sending and the receiving processes may not necessarily write or read data at the same rate, TCP needs buffers for storage. There are two buffers, the sending buffer and the receiving buffer, one for each direction.

The bytes of data being transferred in each connection are numbered by TCP. The numbering starts with an arbitrarily generated number.

After the bytes have been numbered, TCP assigns a sequence number to each segment that is being sent. The sequence number for each segment is the number of the first byte of data carried in that segment.
- The value of the acknowledgment field in a segment defines the number of the next byte a party expects to receive.

###### Error control
Error control includes mechanisms for detecting and resending corrupted segments, resending lost segments, storing out-oforder segments until missing segments arrive, and detecting and discarding duplicated segments. Error control in TCP is achieved through the use of three simple tools: checksum, acknowledgment, and time-out.

###### Congestion detection
TCP uses congestion control to avoid and detect congestion in the network. The slow start (exponential increase), congestion avoidance (additive increase), and congestion detection (multiplicative decrease) strategies are used for congestion control. In the slow start algorithm the size of the congestion window increases exponentially until it reaches a threshold. In the congestion avoidance algorithm the size of the congestion window increases additively until congestion is detected.

TCP uses four timers (retransmission, persistence, keepalive, and time-wait) in its operation.

##### Stream Control Transmission Protocol (SCTP)
SCTP is a message-oriented, reliable protocol that combines the good features of UDP and TCP. SCTP provides additional services not provided by UDP or TCP, such as multiple-stream and multihoming services. 
- A connection-oriented protocol. 
- An SCTP connection is called an association. 
- SCTP provides flow control, error control, and congestion control.

SCTP uses the term packet to define a transportation unit. Control information and data information are carried in separate chunks.

To distinguish between different streams, SCTP uses the sequence identifier (SI).
To distinguish between different data chunks belonging to the same stream, SCTP uses the stream sequence number (SSN).

#### Application Layer
The application layer allows a user to access the services of our private internet or the global Internet.
- the unit of communication at the application layer is a **message**.

An interface is a set of instructions designed for interaction between two entities.

Several interfaces have been designed for communication. Three among them are common: socket interface, transport layer interface (TLI), and STREAM. Although a network programmer needs to be familiar with all of these interfaces, we briefly discuss only the socket interface in this chapter to give the general idea of network communication at the application layer.

##### Socket Interfaces
The socket interface, as a set of instructions, is located between the operating system and the application programs. To access the services provided by the TCP/IP protocol suite, an application needs to use the instructions defined in the socket interface.

![Socket Interface relation to OS](https://raw.githubusercontent.com/ttulka/programming/master/asserts/socket-inteface-relation-to-os.png)

A **socket** is a software abstract simulating a hardware socket we see in our daily life. To use the communication channel, an application program (client or server) needs to request the operating system to create a socket. The application program then can plug into the socket to send and receive data. For data communication to occur, a pair of sockets, each at one end of communication, is needed. In the Internet a socket is a software data structure.

Most of the programming languages have a file interface, a set of instructions that allow the programmer to open a file, read from the file, write to the file, perform other operations on the file, and finally close the file. When a program needs to open the file, it uses the name of the file as it is known to the operation system. When the file is opened, the operating system returns a reference to the file (an integer or pointer) that can be used for other instructions, such as read and write.

The format of data structure to define a socket depends on the underlying language used by the processes.

##### Dynamic Host Configuration Protocol (DHCP)
DHCP serves as a bootstrap when a host is booted and supposed to be connected to the Internet, but the host does not know its IP address.

##### TELNET
TELNET is a general-purpose client-server application program, standard TCP/IP protocol for virtual terminal service as proposed by ISO. 

TELNET is a client-server application that allows a user to log on to a remote machine, giving the user access to the remote system. When a user accesses a remote system via the TELNET process, this is comparable to a time-sharing environment. A terminal driver correctly interprets the keystrokes on the local terminal or terminal emulator. This may not occur between a terminal and a remote terminal driver.

TELNET uses the Network Virtual Terminal (NVT) system to encode characters on the local system. On the server machine, NVT decodes the characters to a form acceptable to the remote machine. NVT uses a set of characters for data and a set of characters for control.

##### Secure Shell (SSH)
Popular remote login application program. SSH, like TELNET, uses TCP as the underlying transport protocol, but SSH is more secure and provides more services than TELNET.

**Port forwarding (SSH tunneling)** use the secured channels available in SSH to access an application program that does not provide security services. Application such as TELNET and SMTP can use the services of SSH using port forwarding mechanism. SSH port forwarding mechanism creates a tunnel through which the messages belonging to other protocol can travel.

![SSH Tunneling](https://raw.githubusercontent.com/ttulka/programming/master/asserts/ssh-tunneling.png)

We can change a direct, but insecure, connection between the TELNET client and the TELNET server by port forwarding. The TELNET client can use the SHH client on the local site to make a secure connection with the SSH server on the remote site. Any request from the TELNET client to the TELNET server is carried through the tunnel provided by the SSH client and server. Any response from the TELNET server to the TELNET client is also carried through the tunnel provided by the SSH client and server.

##### File Transfer Protocol (FTP)
File Transfer Protocol (FTP) is the standard mechanism provided by TCP/IP for copying a file from one host to another.

FTP differs from other client-server applications in that it establishes two connections between the hosts. One connection is used for data transfer, the other for control information (commands and responses).

The **control connection** remains connected during the entire interactive FTP session. The data connection is opened and then closed for each file transferred.

To transfer files using a secure channel is to use another independent protocol called **Secure File Transfer Protocol (SFTP)**. This is actually a program in Unix called sftp that is part of the SSH protocol.

The sftp program is an interactive program that can work like FTP and uses a set of interface commands to transfer files between the SSH client and SSH server.

**Trivial File Transfer Protocol (TFTP)** is designed for need to simply copy a file without the need for all of the features of the FTP protocol.
- TFTP uses the services of UDP on the well-known port 69.
- No provision for security: There is no user identification or password.

##### HTTP
The Hypertext Transfer Protocol (HTTP) is a protocol used mainly to access data on the World Wide Web.
- No separate control connection; only data are transferred between the client and the server.
- HTTP uses the services of TCP on well-known port 80.
- A request message consists of a request line, a header, and sometimes a body.
- A response message consists of a status line, header lines, a blank line and sometimes a body.
- A persistent connection is the default in version 1.1

![HTTP Transaction](https://raw.githubusercontent.com/ttulka/programming/master/asserts/http-transaction.png)

Although HTTP uses the services of TCP, HTTP itself is a stateless protocol, which means that the server does not keep information about the client. The client initializes the transaction by sending a request. The server replies by sending a response.

###### Methods
| Method  | Action |
| ------- | ------ |
| GET     | Requests a document from the server |
| HEAD    | Requests information about a document but not the document itself |
| POST    | Sends some information from the client to the server |
| PUT     | Sends a document from the server to the client |
| TRACE   | Echoes the incoming request |
| CONNECT | Reserved |
| DELETE  | Remove the Web page |
| OPTIONs | Enquires about available options |

###### Request Header Names
| Header            | Description |
| ----------------- | ----------- |
| User-agent        | Identifies the client program
| Accept            | Shows the media format the client can accept
| Accept-charset    | Shows the character set the client can handle
| Accept-encoding   | Shows the encoding scheme the client can handle
| Accept-language   | Shows the language the client can accept
| Authorization     | Shows what permissions the client has
| Host              | Shows the host and port number of the client
| Date              | Shows the current date
| Upgrade           | Specifies the preferred communication protocol
| Cookie            | Returns the cookie to the server
| If-Modified-Since | Returns the cookie to the server

###### Response Header Names
| Header           | Description |
| ---------------- | ----------- |
| Date             | Shows the current date
| Upgrade          | Specifies the preferred communication protocol
| Server           | Gives information about the server
| Set-Cookie       | The server asks the client to save a cookie
| Content-Encoding | Specifies the encoding scheme
| Content-Language | Specifies the language
| Content-Length   | Shows the length of the document
| Content-Type     | Specifies the media type
| Location         | To ask the client to send the request to another site
| Accept-Ranges    | The server will accept the requested byte-ranges
| Last-modified    | Gives the date and time of the last change

![HTTP Reques/Response](https://raw.githubusercontent.com/ttulka/programming/master/asserts/http-request-response.png)

A client can add a condition in its request. In this case, the server will send the requested Web page if the condition is met or inform the client otherwise (eg. _If-Modified-Since_):
```
GET http://www.example.com/information/file1 HTTP/1.1
If-Modified-Since: Thu, Sept 04 00:00:00 GMT
```
```
HTTP/1.1 304 Not Modified
Date: Sat, Sept 06 08 16:22:46 GMT
Server: example.com
(Empty Body)
```
###### Persistent Connection
HTTP version 1.1 specifies a persistent connection by default. In a persistent connection, the server leaves the connection open for more requests after sending a response. The server can close the connection at the request of a client or if a time-out has been reached. The sender usually sends the length of the data with each response. However, there are some occasions when the sender does not know the length of the data. This is the case when a document is created dynamically or actively. In these cases, the server informs the client that the length is not known and closes the connection after sending the data so the client knows that the end of the data has been reached.

![HTTP persistent connection](https://raw.githubusercontent.com/ttulka/programming/master/asserts/http-persistent-connection.png)

##### E-mail
**User agent (UA)** provides service to the user to make the process of sending and receiving a message easier.
- Composes, reads, replies to, and forwards messages,
- handles local mailboxes on the user computers,
- e.g. _mail_, _pine_, and _elm_, or Outlook.

Secure e-mail is possible through two technologies: Pretty Good Privacy (PGP) and SMIME (Secure MIME).

###### Simple Mail Transfer Protocol (SMTP)
The actual mail transfer is done through message transfer agents (MTAs). To send mail, a system must have the client MTA, and to receive mail, a system must have a server MTA. The formal protocol that defines the MTA client and server in the Internet is called Simple Mail Transfer Protocol (SMTP).

![E-mail transfer](https://raw.githubusercontent.com/ttulka/programming/master/asserts/email-transfer.png)

SMTP is a push protocol; it pushes the message from the client to the server. The client must pull messages from the server. Currently two message access protocols are available: POP3 and IMAP4.

![POP3, IMAP4](https://raw.githubusercontent.com/ttulka/programming/master/asserts/pop3-imap4.png)

###### Post Office Protocol, v3 (POP3)
Post Office Protocol, version 3 (POP3) is simple and limited in functionality.

The client opens a connection to the server on TCP port 110. It then sends its user name and password to access the mailbox. The user can then list and retrieve the mail messages, one by one.

POP3 has two modes: the delete mode and the keep mode. In the delete mode, the mail is deleted from the mailbox after each retrieval. In the keep mode, the mail remains in the mailbox after retrieval.

###### Internet Mail Access Protocol, v4 (IMAP4)
IMAP4 is similar to POP3, but it has more features; IMAP4 is more powerful and more complex.
- A user can **check the e-mail header** prior to downloading,
- a user can **search the contents** of the e-mail for a specific string,
- a user can **partially download** e-mail,
- a user can **create, delete, or rename mailboxes** on the mail server,
- a user can create a **hierarchy of mailboxes**.

###### MINE
Multipurpose Internet Mail Extensions (MIME) is a supplementary protocol that allows non-ASCII data to be sent through e-mail.

MIME is a set of software functions that transforms non-ASCII data to ASCII data and vice versa.

MIME defines five headers that can be added to the original e-mail header section.
- MIME-Version
- Content-Type (Text, Multipart, Message, Image, Video, Audio, Application)
- Content-Transfer-Encoding (7bit, 8bit, Binary, Base64, Quoted-printable)
- Content-Id
- Content-Description

![MINE](https://raw.githubusercontent.com/ttulka/programming/master/asserts/mine.png)

### Addressing
![TCP/IP Addresses](https://raw.githubusercontent.com/ttulka/programming/master/asserts/tcp-ip-model-addresses.png)

#### Ports
The label assigned to a process is called a **port address**. 
- a port address is 16 bits in length.

Physical addresses change from hop to hop, but the logical and port addresses usually remain the same.

### IP Address v4
Two devices on the Internet can never have the same address at the same time. However, if a device has two connections to the Internet, via two networks, it has two IPv4 addresses. The IPv4 addresses are universal in the sense that the addressing system must be accepted by any host that wants to be connected to the Internet.
- an IPv4 address is 32 bits long,
- the address space of IPv4 is 2^32 or 4,294,967,296.

In **classful addressing**, the address space is divided into five classes: A, B, C, D, and E.

![IPv4 classful addressing](https://raw.githubusercontent.com/ttulka/programming/master/asserts/classful-addressing.png)

![IPv4 classes](https://raw.githubusercontent.com/ttulka/programming/master/asserts/ipv4-classes.png)

The first address, **network address**, is particularly important because it is used in routing a packet to its destination network.
- the network address is the identifier of a network.

A **network mask** or a default mask in classful addressing is a 32-bit number with n leftmost bits all set to 1s and (32 − n) rightmost bits all set to 0s.
- routers in the Internet normally use the network mask to extract the network address from the destination address of a packet,
- when the destination address is ANDed with the default mask, the result is the network address.

![Network mask example](https://raw.githubusercontent.com/ttulka/programming/master/asserts/network-mask-example.png)

In **subnetting**, a network is divided into several smaller subnetworks (subnets) with each subnetwork having its own subnetwork address.

![Subnetting](https://raw.githubusercontent.com/ttulka/programming/master/asserts/subnetting.png)

In **supernetting**, an organization can combine several class C blocks to create a larger range of addresses. In other words, several networks are combined to create a supernetwork. By doing this, an organization can apply for several class C blocks instead of just one. For example, an organization that needs 1000 addresses can be granted four class C blocks.

In **classless addressing**, the prefix defines the network and the suffix defines the host.
- the prefix length in classless addressing can be 1 to 32.

#### All-Zeros Address
When a host needs to send an IPv4 packet but it does not know its own address.
- used by a host at bootstrap time when it does not know its IPv4 address.

#### All-Ones Address: Limited Broadcast Address
The block `255.255.255.255/32`, which contains one single address, is reserved for limited broadcast address in the current network. A host that wants to send a message to every other host can use this address as a destination address in an IPv4 packet.

#### Loopback Addresses
The block `127.0.0.0/8` is used for the loopback address, which is an address used to test the software on a machine. When this address is used, a packet never leaves the machine; it simply returns to the protocol software.

#### Private Addresses
A number of blocks are assigned for private use. They are not recognized globally. These addresses are used either in isolation or in connection with network address translation techniques (e.g. NAT).

| Block          | Number of IPs | Range                         | 
| -------------- | ------------- | ----------------------------- |
| 10.0.0.0/8     | 16,777,216    | 10.0.0.1 - 10.255.255.254     | 
| 172.16.0.0/12  | 1,047,584     | 172.16.0.1 - 172.31.255.254   |
| 192.168.0.0/16 | 65,536        | 192.168.0.1 - 192.168.255.254 |
| 169.254.0.0/16 | 65,536        | 169.254.0.1 - 169.254.255.254 |

#### Multicast Addresses
The block `224.0.0.0/4` is reserved for multicast communication.

#### Network Address
The first address (with the suffix set all to 0s) in a block defines the network address. It actually defines the network itself (cabling) and not any host in the network.

#### Direct Broadcast Address
The last address in a block or subblock (with the suffix set all to 1s) can be used as a direct broadcast address. This address is usually used by a router to send a packet to all hosts in a specific network. All hosts will accept a packet having this type of destination address.

### Network Address Translation (NAT)
Network address translation (NAT) allows a site to use a set of **private addresses for internal communication** and a set of global Internet addresses (at least one) for communication with the rest of the world.

In most situations only a portion of computers in a small network need access to the Internet simultaneously. This means that the number of allocated addresses does not have to match the number of computers in the network.

#### Address Translation
All of the outgoing packets go through the NAT router, which replaces the source address in the packet with the global NAT address. All incoming packets also pass through the NAT router, which replaces the destination address in the packet (the NAT router global address) with the appropriate private address.

![NAT address translation](https://raw.githubusercontent.com/ttulka/programming/master/asserts/nat-address-translation.png)

Using only one global address by the NAT router allows only one private-network host to access the same external host. To remove this restriction, the NAT router can use a pool of global addresses.

No private-network host can access two external server programs (e.g., HTTP and TELNET) at the same time. And, likewise, two private-network hosts cannot access the same external server program (e.g., HTTP or TELNET) at the same time.

To allow a many-to-many relationship between private-network hosts and external server programs, we need more information in the **translation table**.

### Internet Protocol Version 4 (IPv4)
IP is an unreliable and connectionless datagram protocol a **best-effort delivery service**.
- If reliability is important, IP must be paired with a reliable protocol such as TCP
IP is a connectionless protocol for a packet switching network that uses the datagram approach.
- Datagrams sent by the same source to the same destination could arrive out of order.

Packets in the network (internet) layer are called **datagrams** - variable-length packets consisting of two parts: header
and data.

**Checksum** in IP covers only the header, not the data.

#### Fragmentation
In order to make the IP protocol independent of the physical network, the designers decided to make the maximum length of the IP datagram equal to 65,535 bytes. This makes transmission more efficient if we use a protocol with an MTU of this size. However, for other physical networks, we must divide the datagram to make it possible to pass through these networks.

The source usually does not fragment the IP packet. The transport layer will instead segment the data into a size that can be accommodated by IP and the data link layer in use.

When a datagram is fragmented, each fragment has its own header with most of the fields repeated, but some changed. A fragmented datagram may itself be fragmented if it encounters a network with an even smaller MTU. In other words, a datagram can be fragmented several times before it reaches the final destination.

A datagram can be fragmented by the source host or any router in the path. The reassembly of the datagram, however, is done only by the destination host because each fragment becomes an independent datagram. Whereas the fragmented datagram can travel through different routes, and we can never control or guarantee which route a fragmented datagram may take, all of the fragments belonging to the same datagram should finally arrive at the destination host. So it is logical to do the reassembly at the final destination. An even stronger objection for reassembling packets during the transmission is the loss of efficiency it incurs.

When a datagram is fragmented, required parts of the header must be copied by all fragments.
- Only data in a datagram is fragmented.

### Internet Protocol Version 6 (IPv6)
An IPv6 address is 128 bits or 16 bytes (octet) long (four times of the length address in IPv4).
- The address space of IPv6 contains 2^128 addresses

To make addresses more readable, IPv6 specifies **colon hexadecimal notation** (or colon hex for short) - 128 bits are divided into eight sections:
```
FDEC : BA98 : 7654 : 3210 : ADBF : BBFF : 2922 : FFFF
```
**Zero compression**, can be applied to colon hex notation if there are consecutive sections consisting of zeros only. We can remove all the zeros altogether and replace them with a double semicolon (allowed only once per address):
```
FDEC : 0 : 0 : 0 : 0 : BBFF : 0 : FFFF  =>  FDEC :: BBFF : 0 : FFFF
```
**Mixed representation** of an IPv6 address: colon hex and dotteddecimal notation. This is appropriate during the transition period in which an IPv4 address is embedded in an IPv6 address (as the rightmost 32 bits):
```
FDEC:14AB:2311:BBFE:AAAA:BBBB:130.24.24.18
```
For example, the following is a legitimate address in IPv6, in which the zero compression shows that all 96 leftmost bits of the address are all zeros:
```
::130.24.24.18
```
**CIDR Notation**: IPv6 uses hierarchical addressing. For this reason, IPv6 allows classless addressing and CIDR notation:
```
FDEC::BBFF:0:FFFF/60
```

#### Address Types
In IPv6, a destination address can belong to one of three categories: unicast, anycast, and multicast.

**Unicast Address** defines a single interface (computer or router). The packet sent to a unicast address will be routed to the intended recipient. As we see shortly, IPv6 has designated a large block from which unicast addresses can be assigned to interfaces.

**Anycast Address** defines a group of computers that all share a single address. A packet with an anycast address is delivered to only one member of the group, the most reachable one.

**Multicast Address** also defines a group of computers, each member of the group receives a copy.
IPv6 has designated a block for multicasting from which the same address is assigned to the members of the group.

##### Broadcasting and Multicasting
IPv6 does not define broadcasting, even in a limited version, as IPv4 does.
IPv6 considers broadcasting as a special case of multicasting.

#### Assigned and Reserved Blocks
**IPv4 Compatible Addresses**:  Addresses that use the prefix (00000000) are reserved, but part of it is used to define some IPv4 compatible addresses. In CIDR notation, this block can be defined as `0000::/8`.

**Unspecified Address** in IPv6 is `::/128` (all-zero address). It should never be used as a destination address.

**Loopback Address** in IPv6 is `::1/128`. Used by a host to test itself without going into the network. In this case, a message is created in the application layer, sent to the transport layer, and passed to the network layer. However, instead of going to the physical network, it returns to the transport layer and then passes to the application layer. 
- For testing the functions of software packages in these layers before even connecting the computer to the network.

#### Extension Headers
To give more functionality to the IP datagram, the base header can be followed by up to six extension headers.
- hop-by-hop option,
- source routing, 
- fragmentation, 
- authentication, 
- encrypted security payload, 
- destination option.

#### Tunneling
Tunneling is a strategy used when two computers using IPv6 want to communicate with each other and the packet must pass through a region that uses IPv4. To pass through this region, the packet must have an IPv4 address. So the IPv6 packet is encapsulated in an IPv4 packet when it enters the region, and it leaves its capsule when it exits the region.

#### Header Translation
Header translation is necessary when the majority of the Internet has moved to IPv6 but some systems still use IPv4. The sender wants to use IPv6, but the receiver does not understand IPv6. Tunneling does not work in this situation because the packet must be in the IPv4 format to be understood by the receiver. In this case, the header format must be totally changed through header translation. The header of the IPv6 packet is converted to an IPv4 header.

### Address Resolution Protocol (ARP)
ARP associates an IP address with its physical address. On a typical physical network, such as a LAN, each device on a link is identified by a physical or station address that is usually imprinted on the NIC.

Anytime a host, or a router, needs to find the physical address of another host or router on its network, it sends an ARP query packet. The packet includes the physical and IP addresses of the sender and the IP address of the receiver. Because the sender does not know the physical address of the receiver, the query is broadcast over the network.

- Delivery of a packet to a host or router requires two levels of addresses: logical and physical. A logical address identifies a host or router at the network level. TCP/IP calls this logical address an IP address. A physical address identifies a host or router at the physical level.
- Mapping of a logical address to a physical address can be static or dynamic. Static mapping involves a list of logical and physical addresses; maintenance of the list requires high overhead.
- The address resolution protocol (ARP) is a dynamic mapping method that finds a physical address given a logical address. An ARP request is broadcast to all devices on the network. An ARP reply is unicast to the host requesting the mapping.
- In proxy ARP, a router represents a set of hosts. When an ARP request seeks the physical address of any host in this set, the router sends its own physical address. This creates a subnetting effect.

An ARP request is broadcast; an ARP reply is unicast.

### Internet Control Message Protocol (ICMP)
The Internet Control Message Protocol (ICMP) supports the unreliable and connectionless Internet Protocol (IP).

ICMP messages are encapsulated in IP datagrams. There are two categories of ICMP messages: _error-reporting_ and _query messages_. The error-reporting messages report problems that a router or a host (destination) may encounter when it processes an IP packet. The query messages, which occur in pairs, help a host or a network manager get specific information from a router or another host.

The checksum for ICMP is calculated using both the header and the data fields of the ICMP message.

There are several tools that can be used in the Internet for debugging. We can find if a host or router is alive and running. Two of these tools are _ping_ and _traceroute_.

### Mobile IP
When a host moves from one network to another, the IP addressing structure needs to be modified.

Mobile IP has two addresses for a mobile host: one home address and one care-of address. The home address is permanent; the care-of address changes as the mobile host moves from one network to another.

![Mobile IP](https://raw.githubusercontent.com/ttulka/programming/master/asserts/mobile-ip.png)

When the mobile host sends a packet to the remote host, there is no inefficiency; the communication is local. However, when the remote host sends a packet to the mobile host, the packet crosses the Internet twice.

![Mobile IP inefficiency](https://raw.githubusercontent.com/ttulka/programming/master/asserts/mobile-ip-inefficiency.png)

### Multicasting
A multicast router is response to send a copy of a multicast packet to all members of the corresponding group.
- In multicasting, there is one source and a group of destinations. 
- Multicast routing is more difficult than unicast routing.

![Multicast vs multiple unicast](https://raw.githubusercontent.com/ttulka/programming/master/asserts/multicast-vs-multiple-unicast.png)

Emulation of multicasting through multiple unicasting is not efficient and may create long delays, particularly with a large group.

**Flooding** accomplishes the first goal of multicasting: every network with active members receives the packet. However,
so will networks without active members. This is a broadcast, not a multicast. There is another problem: it creates loops. A packet that has left the router may come back again from another interface or the same interface and be forwarded again. Some flooding protocols keep a copy of the packet for a while and discard any duplicates to avoid loops. The next strategy, reverse path forwarding, corrects this defect.
- Flooding broadcasts packets, but creates loops in the systems.

**Reverse path forwarding (RPF)** is a modified flooding strategy. To prevent loops, only one copy is forwarded; the other copies are dropped. In RPF, a router forwards only the copy that has traveled the shortest path from the source to the router. To find this copy, RPF uses the unicast routing table.
- RPF eliminates the loop in the flooding process.

TBD

## References
- Behrouz A. Forouzan: TCP/IP Protocol Suite (4th)
- https://httpbin.org
- https://www.noip.com
- https://mxtoolbox.com
- [Computer networking 101](https://iximiuz.com/en/posts/computer-networking-101/)
- [How the Internet works](https://eater.net/inet)
- [How error detection works](https://eater.net/crc)