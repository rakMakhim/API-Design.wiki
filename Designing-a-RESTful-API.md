## Table of Contents
## Table of Contents
- [Good API Design](#good-api-design)
  - [Clear Naming](#clear-naming)
  - [Clear Directions](#clear-directions)
  - [Knowledge of use cases](#knowledge-of-use-cases)
  - [Adoptability](#adoptability)
  - [Versioning](#versioning)
  - [Backwards Compatibility](#backwards-compatibility)
- [Verbs](#verbs)
  - [GET](#get)
  - [DELETE](#delete)
  - [PUT](#put)
  - [POST](#post)
  - [PATCH](#patch)
  - [OPTIONS](#options)
  - [HEAD](#head)
- [REST and HTML](#rest-and-html)
- [HTTP Codes](#http-codes)
- [REST API Constraints](#rest-api-constraints)
- [HTTP Method Idempotent and Safe](#http-method-idempotent-and-safe)
- [Authn & Authz](#authn--authz)
- [API Versioning](#api-versioning)
- [Header](#header)

## Good API Design
  - Clear Naming
  - Clear Directions
  - Knowledge of use cases
  - Adoptability
  - Versioning
  - Backwards Compatibility

## Verbs
**GET**
- Retrieve a resource or collection of resources

**DELETE**
  - Deletes a resource

**PUT**
  - Updates a single resource that already exists by replacing it

**POST**
  - Catch-all for HTTP resources
  - Used to change the status or state of a resource
  - Used for anything else that doesn't clearly fit the other verbs

**PATCH**
  - Updates a single resource that already exists by patching the column that is being modified

**OPTIONS**
  - Returns info about API (methods/content type)
  - Does not return an entity body, just metadata in the form of HTTP headers.

**HEAD**
  - Returns info about a resource (version/length/type)
  - Does not return an entity body, just metadata in the form of HTTP headers.

## REST and HTML

HTTP - Protocol  
XML - Markup Language, can add structure to HTTP.  
JSON - Notation, can add context to HTTP.

**REST** is a set of principles and constraints.

**SOAP**
- A fixed process
- Lots of documentations up front
- Detailed scenarios
- Complex error handling

**REST**
- Few arguments
- Docs discovered as you go
- Flexible, based on needs
- Flexible, based on Patterns

## HTTP Codes
| Codes   | Meaning       |
| ------- |:-------------:|
| 100s    | Informational | 
| 200s    | Success       |
| 300s    | Redirect      |
| 400s    | Client Error  |
| 500s    | Server Error  |

## REST API Constraints

### 1. Client-Server Architecture
### 2. Stateless Architecture
  - Stability
  - Scalability
  - Reliability
  - Flexibility
### 3. Cacheable

**HTTP Method Idempotent and Safe**

| HTTP Method | Idempotent | Safe |
|-------------|------------|------|
| OPTIONS     | yes        | yes  |
| GET         | yes        | yes  |
| HEAD        | yes        | yes  |
| PUT         | yes        | no   |
| POST        | no         | no   |
| DELETE      | yes        | no   |
| PATCH       | no         | no   |


- **Idempotence** means the result will never be changed, you can keep calling the method, but the response you get back will always be the same.
- **Safety** is where the resource on the server is not changed in any way. Things might happen on the server, but the resource itself is not modified.  

Generally speaking only safe methods are cacheable. The state of the resources on the server needs to be exactly the same after repeated commands.

### 4. Layered System

- The web has a series of layers working together to pass traffic.
- Counting on direct connections or interactions adds hidden dependencies.

** Advantages **

- DNS Lookups
- Load balancers
- Caching servers
- Logging
- Audit trails
- Authentication
- Authorization  

### 5. Code on Demand
- When a client requests a resource, it also receives the code to act upon it. e.g. javascript webpages e.g gmail
- Allows for flexibility, upgradeability and extensibility.

### 6. Uniform Interfaces Principles
- Identification of resources
- Manipulation of resources through these representations
- Self-descriptive messages
- Hypermedia as the engine of application state (HATEOAS)

## Authn & Authz

**Authn**
- Authentication
- Establish who you are
- Login with credentials

**Authz**
- Authorization
- Establish your permission
- Restricted access

## API Versioning 
Header | URL

**Header**

- The accept header tells the API the data types and formats a client understands. 

**Content negotiation in Accept Header**
- Establish the markup or notation (for example, xml or JSON)
- Establish the media types (Structure of the markup)
- Establish the version of the media type and resource 

**Using the URL**
- Clear and explicit 
- Nothing is lost with copy/paste

*change version if it is not backward compatible