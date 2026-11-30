---
title: Network Pivoting & TCP Relays
hide:
  - navigation
---

# Network Pivoting, TCP Relays & Firewall Security

**SEC504 / GCIH · Authorized training environment · Network security & incident handling**

[Back to projects](../projects.md)

## Project overview

During my SEC504 training at SANS Technology Institute, I worked through a series of Netcat exercises using Linux and Windows virtual machines. The exercises progressed from basic TCP communication and file transfers to remote shell concepts and network relays. The most interesting part was exploring how communication between network segments changes when direct access is restricted but an intermediate host has different connectivity privileges.

My objective was to understand the behavior of the network connections, how Linux interprocess communication supports bidirectional relaying, and what these techniques mean for incident response and network segmentation.

## Environment and tools

| Component | Purpose |
| --- | --- |
| Slingshot Linux and Windows VMs | Controlled training systems |
| Intermediate Linux host | Model an internal host with different network access |
| Internal HTTP server | Provide a service for connectivity and response validation |
| Netcat | Establish TCP clients, listeners and test connectivity |
| Bash, PowerShell and Linux FIFOs | Study shell input/output and interprocess communication |
| cURL and netstat | Examine application responses and TCP socket states |

The following diagrams are original conceptual illustrations of the lab scenarios, not production network diagrams.

## Methodology

### 1. Establishing a networking baseline

The introductory exercises covered checking connectivity between the virtual machines, exchanging text over TCP, and transferring small text files in both directions. I learned to distinguish a client that initiates a connection from a listener that accepts one. The file-transfer exercises also reinforced that the direction of a connection does not necessarily determine the direction in which application data travels.

The exercises included bind and reverse shell concepts. A bind shell waits for an incoming connection on the system hosting the shell; a reverse shell initiates an outbound connection to a waiting listener. Both can provide remote command execution if a shell is attached to the connection. Neither inherently grants additional operating-system privileges.

### 2. Standard relay and named pipes

The first relay scenario modeled a workstation unable to reach an internal HTTP service directly, while an intermediate Linux host could reach that service. The intermediate system lacked the HTTP client used by the workstation, which made understanding TCP byte streams particularly useful.

```text
Workstation ────────X──────── Internal HTTP service
       │                              ▲
       └──── Intermediate host ───────┘
              permitted TCP paths
```

The exercise used separate TCP connections on the intermediate system. A regular shell pipe carries one process's standard output to another process's standard input. A named pipe, or FIFO, supplies an additional interprocess communication channel. Together, these concepts explain how data can travel in both directions through the relay rather than stopping at the intermediary.

For example, `mkfifo` creates a FIFO, and `ls -l` can be used to inspect the resulting file type. A FIFO is not a normal file that permanently stores the transmitted bytes; it is an operating-system mechanism for passing data between processes.

### 3. Advanced relay: asymmetric connectivity

The bonus exercise introduced an additional restriction: the workstation could not initiate a TCP connection to the intermediate host either. The earlier listener-based model therefore no longer matched the permitted connection paths.

```text
Direct workstation-to-service access: blocked
Direct workstation-to-intermediate access: blocked

TCP connection initiation:
Workstation  ◄──── Intermediate host ────► Internal HTTP service

Application data:
Workstation  ◄───► Intermediate host ◄───► Internal HTTP service
```

The advanced exercise modeled two relay roles: a listener-to-listener arrangement on the workstation and a client-to-client arrangement on the intermediate system. The key concept was that a TCP connection, once established, normally supports data transfer in both directions regardless of which endpoint initiated it. The different topology illustrates why inbound filtering alone is not equivalent to complete network isolation.

### 4. Validation and troubleshooting

The lab's validation method combined transport-layer and application-layer evidence. Netcat connectivity checks helped compare accessible and inaccessible paths. Socket inspection with `netstat` differentiated listening ports from established TCP sessions. An HTTP request with cURL provided an application-level check: a response from the internal web service demonstrates more than simply observing an open port.

A timeout alone is not definitive proof of firewall filtering. Routing, host availability, packet loss and other factors can also cause connection failures. In this exercise, the firewall behavior was part of the controlled scenario; in a real investigation, I would corroborate the cause with firewall logs, network captures and endpoint evidence.

## Results and lessons learned

I completed the Netcat training exercises as part of my GCIH coursework. The lab design illustrates the difference between direct connectivity, single-relay communication and an advanced relay under asymmetric access restrictions. The documented validation criterion was an HTTP response received through the intended relay path.

The original terminal captures are not retained here, so this case study describes the exercises and their validation criteria rather than claiming independently measured results, specific timings or presenting example output as my own evidence.

The main takeaway was that security controls need to be evaluated across the full communication path. A connection that appears legitimate from the destination's perspective may have been initiated on behalf of a different system. This also reinforced the importance of understanding TCP connection state, process input/output and the difference between immediate network source and original user activity.

## Defensive implications

| Observation | Defensive consideration |
| --- | --- |
| Intermediate systems may have broader access | Apply least-privilege network segmentation and review internal trust relationships. |
| Outbound sessions can carry bidirectional application data | Review egress policies and monitor unusual outbound destinations. |
| A relay creates multiple distinct connections | Correlate network flow records, firewall events and endpoint socket ownership. |
| Netcat and similar utilities are dual-use tools | Investigate process context, parent processes and unexpected listener or shell activity rather than treating the tool name alone as malicious. |
| The destination may see only the immediate peer | Correlate evidence across hosts and synchronize timestamps before making attribution claims. |

In an enterprise incident, I would validate the alert, scope the affected systems, preserve relevant process and network evidence, and coordinate proportionate containment. Potential remediation would include restricting unnecessary communication paths, addressing the initial host compromise and reviewing monitoring coverage for east-west and outbound traffic.

## Key takeaway

This project strengthened my understanding of how offensive techniques relate to defensive investigations. Instead of treating a successful network connection as sufficient evidence, I learned to think about the underlying connection direction, application behavior, trust boundaries and evidence needed to explain the activity.

*Training context: SANS SEC504, Hacker Tools, Techniques & Incident Handling. This is a personal learning summary with original conceptual diagrams. Course handouts, exact challenge solutions, credentials and flags are intentionally excluded.*
