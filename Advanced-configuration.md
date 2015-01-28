#### **Gateway configuration**

   * Backlog size

Backlog size used by the server socket. Default value 4000

   * Receive/Send buffer size

Size of the buffer used by the sockets to read/write. Default value 20480

   * Read time out

Time out used when reading on a socket. Default valute 24h

   * Compression threshold/level/enable

Configurations used for the compression. Default value: compression disabled.

   * NIO enabled

To use NIO instead blocking sockets. Default value: NIO disabled


#### **Transport configuration**

   * Connection pool time out

Time out used to closed unused connections. Default value 10mn

   * Socket time out

Time out used to wait for a new connection before throwing an exception. Default value 24h

   * Ping time out

Time out used to wait while pinging the socket at transport layer. Default value 30s

#### **Connection configuration**

   * GC time out

Time out used by the GC before checking for ping remote objects. Default value 20mn

   * GC client time out

Clients period of pinging the remote GC in order to make interest for the remote objects. Default value 2mn

   * Record statistics

Boolean used to activate the statistics at the socket level.