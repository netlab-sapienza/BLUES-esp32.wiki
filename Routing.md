# Routing
An important section of our work relates to Routing protocols in the network.

Each device in the network is identified by a unique address called __Bluetooth Device Address__ (or BDA), formed by 48 bits (6 bytes). Android phones also have this address, however, from Android 6.0 it is hidden for security issues, however, the BlueTooth module can generate a random MAC which, we assume to remain unique during the network operations.

How can two nodes contained in the same network exchange data between each other ? how do they know each other? What happens if one of them disconnects from the network?
In order to answer these questions, we should understand how the multi-hop system works in our project.
## MultiHop
Due to BLE limitations, each device may connect directly to at most 7 devices, therefore, we may need to build a deeper network to host more devices.
## Routing Table
Each device of the network contains a structure called __Routing Table__ (or RTable abbreviated) where each entry represents a device in the network.

