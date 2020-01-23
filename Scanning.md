# Scan Architecture
A scanning procedure can be started either from a Slave or Master entity, which correspond respectively to Central/Client and Peripheral/Server for our project purposes. In particular, GATT protocol stands that a Server and therefore a Master can both do scanning and advertising during its life. However, contemporary scanning and advertising procedures are not supported by ESP-32 devices which forced us to introduce the so-called *internal client* structures. These special types of clients can be registered by a Master in order to scan the area and eventually connect to other Server devices. During this procedure, a Master won't be able to advertise itself but will instead wait a scan time period before starting back its routine. For the moment we managed to have a maximum of 3 internal clients per Master to use for Server to Server communication, either incoming or outgoing. The other 4 slots, for a total of 7 (which is the maximum number of connectable devices defined in BLE standards), are reserved for the other Slaves to establish a connection. Future improvement is to dynamically change the number of Servers' slots from a minimum of 1 to a number K ∈ [1,7] which could be computed with respect to network needs.

We decided that a Master device advertises itself with a standard name which is "SERVER-CX-SY":
- X stands for the number of clients (Slaves) connected
- Y stands for the number of servers (Masters) connected using an *internal_client* structure, either incoming or outgoing

This project choice is useful to understand the number of connected devices in a network and visualize how it grows during the experimentation.

# Events and primitives
All scan procedures are contained in [kernel](/BE-Mesh/esp32-ble-mesh/tree/master/components/bemesh/src/kernel/kernel.c) file which is dedicated to low-level management. We'll proceed with an accurate analysis based on who's calling the scanning functions with regard to GAP and GATT events.

## Slave
A Slave/Client device can scan the environment looking for a Master to connect with. A new connection is managed by a dedicated GAP callback which is installed as soon as the application starts calling *ble_esp_startup()*. GAP callback function is *esp_gap_cb()* which takes as parameters the *esp_gap_ble* event and a structure of *params* containing data of event. Most important events are the one for the scan parameters setting, start/stop scanning and found devices. In particular, another callback *endscanning_cb* is called inside the stop scanning event, which triggers an upper-tier function and gives control back to the main application. The fundamental primitives from Esp-Idf toolchain used in this section are
```
esp_ble_gap_start_scanning(uint32_t t_sec)
```
which starts the scanning mode for *t_sec* seconds and
```
esp_ble_gattc_open(esp_gatt_if_t gattc_if, esp_bd_addr_t remote_bda, esp_ble_addr_type_t remote_addr_type, bool is_direct)
```

used to request a connection to a device with a certain *remote_bda* using a *gattc_if* interface.
<br/>
<br/>
However, multiple wrappers using Esp-Idf primitives have been implemented (kernel [library](/BE-Mesh/esp32-ble-mesh/tree/master/components/bemesh/include/kernel.h)), in particular:
```
void scan(uint8_t duration, uint8_t num_internal_client)
```
Starts the Slave scanning procedure iff *num_internal_client* == 0. See next section for Master's use.
```
uint8_t connectTo(struct device dev, uint8_t flag_internal, uint8_t num_internal_client)
```
Tries to establish a connection with a device *dev* iff *flag_internal* == 0. See next section for Master's use.
```
void processDevice(esp_ble_gap_cb_param_t *scan_result, uint8_t *adv_name, uint8_t adv_len);
```
Prepares a *scan_res[SCAN_LIMIT]* array adding a new device parsed from *scan_result*.
```
bool is_scanning()
```
Returns True iff the Slave is scanning, False otherwise. Same use for Master section.
<br/>
<br/>
As you can see many of the provided functions can both be used by a Slave and a Master to avoid redundancies and reduce code verbosity. Another shared structure is the one for a *device*, defined as:
```
struct device {
  uint8_t* dev_name;    // Name of the device
  uint8_t* mac;         // Mac address of the device
  uint8_t addr_type;    // BLE addr type
  uint8_t clients_num;  // Number of clients connected to that device
  uint8_t rssi;         // Received signal strength indication
}
```
which is useful for a complete track of the devices found after the *scan* function. In fact, the scan procedure returns a complete list of objects *struct device* once it ends. The selection of the Server to connect with is then taken in the Application layer using some criteria explained [here](/BE-Mesh/esp32-ble-mesh/wiki/Scanning#application-layer).

With regard to GATT protocol, Slaves have another callback called *gattc_profile_event_handler()* that handles another set of events different from GAP ones. In fact, in this part, we assume that a connection request has been sent to a Master so that we can manage it. The event of interest here, for the scanning part, is the *ESP_GATTC_CONNECT_EVT* event which ensures that the connection was successful.

## Master
A Master/Server device is mainly in an advertising state but can also decide to register one of its *internal clients* to look for other Masters and exchange data, e.g. routing tables (see [routing](/BE-Mesh/esp32-ble-mesh/wiki/Routing) section). Just like a Slave, there are GAP and GATT callbacks for the Server-side and GAP/GATT callbacks for each client, which are completely identical to the one mentioned in the Slave section except the use of some specific variables/semaphores. The new part instead is the registration of an *internal client* using *register_internal_client(uint8_t client_num)* function and calling the scanning functions with a new set of parameters. In particular:
```
void scan(uint8_t duration, uint8_t num_internal_client)
```
Starts the internal client scanning procedure iff *num_internal_client* is equal to {SERVER_S1, SERVER_S2, SERVER_S3}.
```
uint8_t connectTo(struct device dev, uint8_t flag_internal, uint8_t num_internal_client)
```
Tries to establish a connection with a device *dev* iff *flag_internal* == 1 and *num_internal_client* is equal to {SERVER_S1, SERVER_S2, SERVER_S3}.
```
void processDevice(esp_ble_gap_cb_param_t *scan_result, uint8_t *adv_name, uint8_t adv_len);
```
Prepares a *scan_res[SCAN_LIMIT]* array adding a new device parsed from *scan_result*. Same as Slave.
```
bool is_scanning()
```
Returns True iff one of the internal clients is scanning, False otherwise.

# Connection steps
After a full scanning of the environment has been done, the Slave entity, either a Client or an internal one, is ready to select one of the Master devices returned by the scan procedure. 

<br/>
<br/>
<p align="center">
<img src="https://i.ibb.co/YPtdggd/something-1.jpg" width="500" height="600" />
<\p>



As shown in the image, the connection procedure is composed of several steps. A connection attempt is done using the *connectTo()* function explained in the previous [section](/BE-Mesh/esp32-ble-mesh/wiki/Scanning). Now the Master has to decide if accept or deny this connection and in case of success, it sends back the connection parameters (latency, interval, timeout) using *esp_ble_gap_update_conn_params()* primitive. Now that the connection is established the Slave sends a MTU request using *esp_ble_gattc_send_mtu_req()* and at the same time  looks for the available services and characteristics using *esp_ble_gattc_search_service()*. Master simply replies with the data requested by the Slave. Now that services have been discovered the Slave registers for notifications using *esp_ble_gattc_write_char_descr()* primitive and eventually sends another message having value 0x04 which let know the server if the client connecting is an internal one i.e. another Master. Now the Master registers the Slave for notifications which may be a change in characteristics or a connection to a new device on the network.

# Application layer
Explanation of Scan use in upper-tier + wrappers + choices criteria.