# BE-MESP Messages
Here lies the list of possible messages that can be sent through the BE-MESP network.

## Elementar Types
There are two main types of headers that a message can inherit:
* __MessageHeader__: Generic message header. Used to generate any generic purpose message. It contains the following parameters:
  * Target Address
  * Source Address
  * Message ID
  * No. Hops
  * Sequence Number
  * Payload Size
* __IndexedMessage__: Message header used for indexable payload (ie. transmission of an array). It inherits all the header information of MessageHeader, but also contains a new variable for entries number in the payload:
  * MessageHeader data
  * Entries

## Routing Messages
The following messages are used for the routing procedure.
* __