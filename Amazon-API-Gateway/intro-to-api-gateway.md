## Definition
What is an API Gateway?
An API Gateway is a program that sits between a single-entry point and multiple backends. 

API Gateway allows for throttling, logging, routing logic or formatting of the request and response

### Amazon API Gateway
is a solution for creating secure APIs in your cloud environment at any scale. Create APIs that act as a front door for applications to access data, business logic, or functionality from back-end services. 

### HTTP, REST, and API endpoints
- Hypertext Transfer Protocol (HTTP):it is a communication protocol that defines a set of rules that clients and servers follow to exchage information

- Representational State Transfer (REST): an architectural style for designing APIs around resources, such as customers, products, or orders

- API endpoint: an destination address of a request and also the specification of operation or resource you want to interact with 
    - Hostname: a name used to identify a host or a network service 


### Three types of APIs 
1. Rest API (API Gateway V1)
- Complete control over request and response
- Most feature rich
- Higher costs
- Both Private and Public API options

2. HTTP API (API Gateway V2)
- Low latency
- Simplier feature set
- Low costs 
- Only Public APIs

3. WebSockets API
- Persistent connections for real-time use cases such as chat applications or dashboards 