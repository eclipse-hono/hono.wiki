# Short Term (2016)

1. Define APIs
    Telemetry
    Command & Control
    Device Registration
    Access Management
1. Telemetry Support
    direct messaging (routed not brokered)
    based on Artemis
    based on RabbitMQ
1. Command & Control
    based on Artemis
    based on RabbitMQ
1. Multi-Tenancy
    multiple customers (tenants) can share the same Hono instance
    tenants have their own separate namespaces
    devices are associated with a tenant
1. Device Provisioning
    basic lifecycle handling (e.g. *NEW* -> *PROVISIONED* -> *ACTIVATED* -> *QUARANTINED* ...)
1. Authorization
    Business Applications MAY see data of devices belonging to the tenant that the principal the application authenticated as belongs to
    Business Applications MAY interact with devices belonging to the tenant that the principal the application authenticated as belongs to
1. Protocol Adapters
    HTTP
    MQTT
    LWM2M
1. Deployment Model
    Docker
    Cloud Foundry
    
# Mid Term (2017)

1. High-throughput, parallel ingestion of Telemetry data
1. Alternative device identifiers (provided by client applications) 

# Out of Scope

???