# Routing
An important section of our work relates to Routing protocols in the network.

Each device in the network is identified by a unique address called __Bluetooth Device Address__ (or BDA), formed by 48 bits (6 bytes). Android phones also have this address, however, from Android 6.0 it is hidden for security issues, however, the BlueTooth module can generate a random MAC which, we assume to remain unique during the network operations.

How can two nodes contained in the same network exchange data between each other ? how do they know each other? What happens if one of them disconnects from the network?
In order to answer these questions, we should understand how the multi-hop system works in our project.
## MultiHop
Due to BLE limitations, each device may connect directly to at most 7 devices, therefore, we may need to build a deeper network to host more devices.

BE-MESH let the devices autonomously decide which role they should take in the network between:
* __Server__: Becomes a Relay in the network, advertising himself to new clients, accepting connections and generally retransmitting messages to other devices.
* __Client__: Becoming a "passive" user of the network by using its p2p structure to talk with other devices through the use of messages

We're going to discuss this decision process in another chapter, however, we want to emphasize the structure and operations regarding message passing inside the network, and more in general, how its evolution is handled.
## Routing Table
Each device of the network contains a structure named __Routing Table__ (or RTable abbreviated) in which data regarding network's devices are stored.

![](https://user-images.githubusercontent.com/5305530/71772937-8d251f00-2f54-11ea-9cfb-4b45cd050ad0.png)

As we can see in the picture above, each row of the table contains useful data regarding the device, namely:
* __Target Address__: BDA of the device whose row is referred to. May not be close to the current device.
* __Next Hop Address__: BDA of the current device`s neighbor whose closer to the target. This device will receive the message in case we want to talk with the target.
* __Flags__: Reserved Byte, useful for storing relevant information regarding the target (like internet access, GPS availability, etc).

# Routing Triggers
Before talking about events in the network, let's define some terminology we're going to use regarding the network topology:
* __Piconet__: A network formed by a single server and at most 7 clients. Each client may talk with other neighbours through relaying messages to the server, which will later forward the message directly to the correct device.
* __Scatternet__: A set of connected piconets through Server/Server interconnections. Communication between clients may require multiple retransmission of the message across the network.

A Server node may see two relevant events during its lifecycle:
1. __Establish__ a connection with a new client, expanding its piconet.
2. __Discovery__ and connection to a new piconet (or a scatternet).

In the first case, after a secure connection is established, the Server will fill a new entry in the rtable setting as target and hop, the new device's BDA. Then it proceeds to notify all it's neighbours of its new entry, making communication possible with it.

In the second case, once two servers establish connections, at different time intervals they may execute the __Routing Discovery Procedure__.

In this case, the target server is requested to share its routing table, in order to expand the devices' knowledge of the new scatternet composition. This protocol require both servers to request and receive the routing table, compare and decide how to reorder the rtable.

![](https://user-images.githubusercontent.com/5305530/71773186-edb65b00-2f58-11ea-9027-6c33d29099de.png)

__Attention__ On bigger scatternet's the transmission of the routing table may become an issue, due to spatial size of the table itself.


