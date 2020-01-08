# BE-MESP Messages
Here lies the list of possible messages that can be sent through the BE-MESP network.

## Elementar Types
There are two main types of headers that a message can inherit:
* __MessageHeader__: 
  * Generic message header. Used to generate any generic purpose message. It contains the following parameters:
    * Target Address
    * Source Address
    * Message ID
    * No. Hops
    * Sequence Number
    * Payload Size
* __IndexedMessage__: 
  * Message header used for indexable payload (ie. transmission of an array). It inherits all the header information of MessageHeader, but also contains a new variable for entries number in the payload:
    * MessageHeader data
    * Entries

## Routing Messages
The following messages are used for the routing procedure.
* __RoutingDiscoveryRequest__(MessageHeader): 
  * Request for the routing discovery procedure. The target should answer this request with a RoutingDiscoveryResponse. This message contains no payload as it's only purpose is to notify another device of the given request.
* __RoutingDiscoveryResponse__(IndexedMessage): 
  * Response for a received RoutingDiscoveryRequest.
    * std::array<routing_params_t, ROUTING_DISCOVERY_RES_ENTRIES_MAX>
* __RoutingUpdateMessage__(IndexedMessage): 
  * Used to notify neighbours of recent updates in the routing table of a device.
    * std::array<routing_update_t, ROUTING_UPDATE_ENTRIES_MAX>
* __RoutingSyncMessage__(IndexedMessage): 
  * Used to synchronize the vector clock of the network devices. Each entry in the payload represent a cell of the vector clock of the sender.
    * std::array<uint8_t, ROUTING_SYNC_ENTRIES_MAX>
* __RoutingPingMessage__(MessageHeader): 
  * Used for flooding in the network. Mostly used for research purpose.
    * pong_flag: 0 if the message is a __PING__. 1 if the message is a __PONG__.