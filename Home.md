Welcome to the WebUDP wiki!

Terms:
Signaling Server - A server that provides a mechanism for exchanging data about the networking situation so you can negotiate the connection. What you use as a signaling server is up to you, it can be a REST api, websocket, firebase, whatever. 

Candidate: A possible connection configuration (IP + port to IP + port).

ICE Server (STUN / TURN): A third party server that peers connect to determine their useable ports, NAT status, and external IP address, so they can generate candidates.

Offer/Answer: A handshake containing information such as the supported WebRTC version, audio/video codecs, etc.

Connection flow:
* Client connects to the signaling server.
* Client creates a WebRTC connection offer, and sends it over the signaling server.
* Server creates a WebRTC connection answer, and sends it back to the client over the signaling server.
* Both parties connect to their configured ICE servers to determine their candidates.
* Client and server begins a negotiation of candidates over the signaling server involving many back and forth messages until they reach an agreement.
* WebRTC connection is established
* Data channel is opened