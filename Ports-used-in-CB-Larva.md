This page describes ports used in CB-Larva

### The ports used in Cloud-Barista Network (cb-network) system

| Port number |        Service name        | Protocol       | Description                                          | Accessed from                                                                                           |
|:-----------:|:--------------------------:|----------------|------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
|     2379    |            etcd            | TCP            | It is the official etcd port for client request.     | - cb-network controller<br>- cb-network agent<br>- cb-network admin-web<br>- cb-network cladnet-service |
|     2380    |            etcd            | TCP            | It is the official etcd port for peer communication. | - peer server in etcd cluster                                                                           |
|     8053    | cb-network cladnet-service | TCP            | It is the port for gRPC server.                      | - cb-network admin-web                                                                                  |
|     8054    |    cb-network admin-web    | HTTP/WebSocket | It is the port for web server / WebSocket server.    | - a web browser (client)                                                                                |
|     8055    |      cb-network agent      | UDP            | It is the port for the cb-network agent.             | - peer cb-network agent                                                                                 |