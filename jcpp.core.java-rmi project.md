jcpp.core.java-rmi project is a Java implementation of an RPC server. 

The first implementation is in Java and it was after re-written in C++ using JCPP in the jcpp.core.rmi project.

It has more features than the RMI implementation provided by Java.

This page will try to explain its usage and some advanced features.

###   How to start the server 

``    

     EndPoint endPoint=new EndPoint("localhost",9876,"site1"); 
      
     Server server=Server.create(endPoint,new TransportRouter(),new ConnectionConfiguration()); 
      
     RemoteSample rs=new RemoteSample(); 
      
     server.getRegistry().bind(IRemoteSample.class.getName(),rs,new Class[]{IRemoteSample.class});
        
``

* An endpoint corresponds to the address of a running server.

It is composed of a host, a port and a site name. 

The site name will be used with the TransportRouter configuration to do tunneling.  

This is useful when there are ports restrictions and you want to proxy all the calls via one server. 


* A TransportRouter is used to configure tunneling.

The socket layer uses the provided information to reach the targeted host and port. 


* Once the server is created, the bind call will export the object with a given Id and interfaces that you want to export.


###  How to lookup a server and do a remote call


* You have to also create a server instance. Both a client or a server should create a Server object


* Then use the local server instance to lookup the remote IServer

`

    IServer remoteServer=localServer.lookup(remoteEndPoint,IServer.class);
 
`

* From the remoteServer, we can access the IRegistry that will allow us to lookup a remote object given its Id

###  Usage of a Gateway server

A gateway server can be run using the following main jcpp.rmi.server.impl.gateway.Gateway

Behind the scenes, at the socket layer opening a socket can be translated into opening n sockets through the gateway servers. This decision is based on the configuration of the ITransportRouter

###  ITransportRouter

''   
     
     public interface ITransportRouter {
     
          public Route findRoute(String localSite, EndPoint remoteEndPoint);
     
     }

    ''

This object will decide which route to take based on the current site passed in parameter and the targeted site which is represented by the remoteEndPoint object.


###  Useful listeners

There are several type of listeners that will allow the local server or the remote server to be notified on certain events. 
         
         1. IInvocationListener used to follow method invocations
         2. IInvocationExceptionHandler called when exception occurs
         3. INotExportedObjectListener called when marshalling an non exported object
         4. INotSerializableObjectHandler called when a non serializable object is encountered while serializing
         5. IGCClientListener used when object are un/exported
         6. ILifecycle used when client endpoints are closed


              

Each time an object is used by endpoint there is a pinging mechanism put in place.

The client can be notified that the used remote object is not valid anymore.



