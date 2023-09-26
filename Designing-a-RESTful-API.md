## Table of Contents
- [Good API Design](#good-api-design)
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
  - [Client-Server Architecture](#1-client-server-architecture)
  - [Stateless Architecture](#2-stateless-architecture)
  - [Cacheable](#3-cacheable)
- [HTTP Method Idempotent and Safe](#http-method-idempotent-and-safe)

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

## HTTP Method Idempotent and Safe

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
