The following sections contain options for Hono's overall system topologies. The options mainly differ in the approach taken for connecting clients to Hono and how existing MOM infrastructure is used.

# Direct Connection

In this option clients connect directly to Hono (or any of its sub-components) using AMQP 1.0. Hono is responsible for managing the connections and implementing Hono's API.

![Direct Connection](Connect_directly.png)

# Connection via dedicated Router

In this option clients connect to a dedicated AMQP 1.0 router component which is responsible for managing the connections. Hono also connects to this router component as an AMQP client. The router component forwards API messages from clients to Hono which provides the implementation of the API. Hono leverages existing MOM infrastructure for implementing the northbound telemetry data channel and the southbound command & control endpoints representing the devices.

![Connect via dedicated Router](Connect_via_dedicated_Router.png)

# Connection via Message Broker

This option is similar to the previous option with the main difference being that the routing of incoming messages from clients is not done by a dedicated (separate) router component but instead by the same (AMQP 1.0 based) MOM infrastructure that is used for implementing the northbound telemetry data channel and the southbound command & control endpoints representing the devices. Hono's main responsibility in this case is implementing the API.

![Connect via Message Broker](Connect_via_MOM.png)
 
