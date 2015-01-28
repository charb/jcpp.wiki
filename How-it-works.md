JCPP RMI is composed of 3 main layers.

## **Transport layer**

This layer deals only with very low level features like: 

   * opening sockets or server sockets

   * caching of sockets, threads

#### **TransportConfiguration class**

The configuration class that will be used by this layer.

#### **EndPoint class**

This class is the unique address of server. It contains the needed information to be able to connect to a JCPP RMI server.

#### **Connection class**

Represents a virtual connection between a client and a server. Behind the scenes, a simple wrapper of a socket that provides ease access to the upper layers.


#### **Connections class**

Represents all virtual connections between a given client and a given server. A daemon thread checks for any non used connection and frees it.


#### **TransportRouter class**

JCPP RMI allows to tunnel remote calls through several servers, gateways. In order to that, we use site definitions and routes that define how to tunnel through gateways.


#### **Transport class**

The entry point of the layer. It offers the following features:

   * cache by EndPoint the Connections instances
 
   * pool of threads used by the newly created sockets

   * calls the upper layer to handle the new created socket

   * compression of the sent/read data

   * statistics on the sent/read data


## **Gateway layer**

This layer implements the tunneling. All the idea is to use intelligent sockets/server sockets that behind the scenes will forward the calls to several servers, the gateways.

#### **GatewayConfiguration class**

Configuration class of the layer.

#### **Gateway class**

The class that will start the Gateway server.

