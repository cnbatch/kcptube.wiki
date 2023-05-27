## Basic Introduction
Anyone who has used home broadband from the three major telecom operators in China and needs to connect to other home networks will almost always experience UDP speed restrictions. In order to avoid the QoS targeting UDP by the three major telecom operators, I have developed a tool,  named [UDP Hop](https://github.com/cnbatch/udphop)。The principle of this tool is to regularly change the port number.

However,  UDP Hop can only forwards UDP traffic. In order to forward TCP traffic using UDP, KCP Tube is developed. The reliable retransmission of KCP ensures that the forwarded TCP packets will not be lost.

Another reason why I developed KCP Tube is that other KCP forwarding tools can only forward TCP traffic, but I need to forward UDP traffic as well. This is mainly for the convenience of playing games.

Of course, in fact, both udphop and kcptube were conceived at the same time. So for convenience, KCP Tube was first developed with a framework, and then trimmed into udphop based on KCP Tube. Then the patch code of udphop was merged back into KCP Tube in reverse.

In order to facilitate the use of Full Cone NAT users, when KCP Tube runs in server basic mode, it can use STUN to punch holes, and supports both IPv4 and IPv6.

Just like the purpose of [KCP](https://github.com/skywind3000/kcp) itself, the main goal of KCP Tube is to reduce latency, rather than focusing on transmitting large amounts of data. Can it transmit large amounts of data? Yes, but the effect may not be better than existing TCP forwarding tools.

### No Multiplexing
KCP Tube does not use multiplexing. For every inbound connection accepted, a corresponding outbound connection is created.

The reason for doing this is to avoid the QoS of the ISP. In multiplexing mode, once a port number is subject to QoS, it will cause other sessions sharing the same port number to be blocked until the port number is changed.

The connections are independent of each other, so even if a port number is subject to QoS, only this session is affected, and other sessions are not affected.

Unless encountering extremely strict ISPs, the speed limit is targeted at the entire IP address. However, in this case, whether to use multiplexing or not is of no use.

### Supported Modes
Currently 3 modes are supported:
- Client Mode
- Servers Mode
- Relay Mode

## Usage
### Command
`kcptube config.conf`
or
`kcptube config1.conf config2.conf`
If there are multiple files, you can then add them.

#### Examples of Client and Server Mode
Please refer [General Configuration](./General-Configurations%EF%BC%9A-Client-%E2%86%94-Server) introduction page

#### Example of Realy Mode
Please refer [Relay Mode Configuration](./Relay-Mode-Configurations) introduction page

## Parameters
Please refer [parameter list](./Parameters)