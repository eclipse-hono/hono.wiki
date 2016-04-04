# Short Term (2016)

1. Define APIs
    1. Telemetry
    1. Command & Control
    1. Device Registration
    1. Access Management
1. Telemetry Support
    1. direct messaging (routed not brokered)
    1. based on Artemis
    1. based on RabbitMQ
1. Command & Control
    1. based on Artemis
    1. based on RabbitMQ
1. Multi-Tenancy
    1. multiple customers (tenants) can share the same Hono instance
    1. tenants have their own separate namespaces
    1. devices are associated with a tenant
1. Device Provisioning
    1. basic lifecycle handling (e.g. *NEW* -> *PROVISIONED* -> *ACTIVATED* -> *QUARANTINED* ...)
1. Authorization
    1. Business Applications MAY see data of devices belonging to the tenant that the principal the application authenticated as belongs to
    1. Business Applications MAY interact with devices belonging to the tenant that the principal the application authenticated as belongs to
1. Protocol Adapters
    1. HTTP
    1. MQTT
    1. LWM2M
1. Deployment Model
    1. Docker
    1. Cloud Foundry
    
# Mid Term (2017)

1. High-throughput, parallel ingestion of Telemetry data
1. Alternative device identifiers (provided by client applications) 

# Out of Scope

???