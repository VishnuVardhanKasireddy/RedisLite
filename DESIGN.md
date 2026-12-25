# RedisLite — Design Document

## 1. Project Overview

### 1.1 Introduction

RedisLite is a lightweight, Redis-inspired in-memory key-value database server written in C++20.

The project aims to explore and implement the fundamental concepts behind an in-memory database system, including data storage, network communication, protocol parsing, command execution, persistence, and concurrency.

RedisLite will initially support basic key-value operations through a TCP-based client-server architecture. It will progressively evolve through well-defined development milestones, introducing additional capabilities as the underlying system becomes stable.

### 1.2 Project Objectives

The primary objectives of RedisLite are:

- **In-memory storage:** Implement an efficient key-value storage engine with fundamental data operations.
- **Network communication:** Build a TCP server capable of accepting and handling client requests.
- **Protocol implementation:** Implement a subset of the RESP2 protocol for structured client-server communication.
- **Command execution:** Design a command processing system that validates and executes supported database operations.
- **Data persistence:** Implement an Append-Only File (AOF) mechanism to preserve database state across restarts.
- **Concurrency:** Explore concurrent client handling and synchronization while maintaining data consistency.
- **Systems programming:** Apply C++20 and Linux system programming concepts to build and understand a complete server application.

### 1.3 Design Philosophy

RedisLite will follow these principles:

- **Simplicity first:** Start with the minimum functionality required for a working database server.
- **Separation of concerns:** Keep networking, protocol handling, command execution, storage, and persistence logically independent.
- **Correctness before performance:** Prioritize predictable behavior, data integrity, and proper resource management before optimization.
- **Incremental development:** Introduce complexity progressively through independently testable milestones.
- **Understandable implementation:** Prefer explicit implementations and well-understood system interfaces over unnecessary abstractions and external frameworks.

## 2. Scope and Non-Goals

### 2.1 Project Scope

RedisLite will be developed incrementally, starting with a minimal key-value database and gradually introducing more advanced database and server capabilities.

The planned scope includes:

#### Core Functionality

- In-memory key-value storage using an appropriate data structure.
- Basic database operations such as `SET`, `GET`, `DEL`, and `EXISTS`.
- Command validation and execution.
- Consistent handling of invalid commands and malformed requests.

#### Networking and Communication

- TCP-based client-server communication.
- Support for multiple client connections.
- RESP2 subset implementation for request parsing and response serialization.
- Handling of partial and multiple requests received over a TCP connection.

#### Persistence

- Append-Only File (AOF) based persistence.
- Database state recovery during server startup.
- Basic handling of persistence failures and incomplete log entries.

#### Advanced Capabilities

- Key expiration and time-to-live (TTL).
- Additional data structures such as lists, sets, and hashes.
- Improved concurrency and client handling.
- Performance measurement and optimization.

These capabilities will be introduced only after the foundational components are implemented and tested.

### 2.2 Initial Scope

The initial implementation will focus on a string-based key-value database.

The first functional version will aim to provide:

- An in-memory storage engine.
- Basic key-value operations.
- A command execution layer.
- Unit tests for core functionality.

Networking, protocol support, and persistence will be introduced in subsequent milestones.

### 2.3 Non-Goals

RedisLite is not intended to be a complete replacement for Redis or a production-ready distributed database.

The following capabilities are outside the initial project scope:

- Full Redis command and protocol compatibility.
- Distributed clustering and replication.
- High availability and automatic failover.
- Authentication, authorization, and role-based access control.
- Advanced query processing and indexing.
- Transaction support and distributed transactions.
- Production-grade security and operational management.
- Compatibility with every existing Redis client and library.

These limitations help keep the project focused on understanding and implementing core database and systems programming concepts.

### 2.4 Scope Management

New features will be evaluated based on their relevance to the project's learning objectives and the stability of existing components.

Features will not be introduced solely to increase the project's complexity. Correctness, maintainability, and a working implementation will take priority over feature count.

## 3. System Architecture

### 3.1 Architectural Overview

RedisLite follows a modular, layered client-server architecture. Each layer is responsible for a specific part of request processing, allowing components to be developed, tested, and maintained independently.

The system consists of the following major components:

1. **Server:** Initializes and coordinates the application components.
2. **Networking Layer:** Manages TCP connections and data transmission between clients and the server.
3. **Protocol Layer:** Parses incoming RESP2 requests and serializes server responses.
4. **Command Execution Layer:** Validates commands, determines the requested operation, and coordinates execution.
5. **Storage Engine:** Manages in-memory key-value data and provides the core database operations.
6. **Persistence Layer:** Records database modifications and restores database state using an Append-Only File (AOF).

### 3.2 Component Interaction

The components interact through a defined request-processing flow.

```
                 +------------------+
                 |      Client      |
                 +------------------+
                          |
                          | TCP Connection
                          |
                 +------------------+
                 | Networking Layer |
                 +------------------+
                          |
                          | Received Bytes
                          |
                 +------------------+
                 |  Protocol Layer  |
                 |   (RESP2 Parser) |
                 +------------------+
                          |
                          | Parsed Command
                          |
                 +------------------+
                 | Command Execution|
                 |      Layer       |
                 +------------------+
                          |
                          | Database Operation
                          |
                 +------------------+
                 |  Storage Engine  |
                 +------------------+
                          |
               +----------+----------+
               |                     |
               |                     |
      +----------------+    +------------------+
      |   Persistence  |    |  Operation Result|
      |     Layer      |    +------------------+
      +----------------+              |
               |                      |
               +----------+-----------+
                          |
                 +------------------+
                 | Protocol Layer   |
                 | (RESP2 Serializer)|
                 +------------------+
                          |
                          | Response Bytes
                          |
                 +------------------+
                 | Networking Layer |
                 +------------------+
                          |
                 +------------------+
                 |      Client      |
                 +------------------+
```

## 4. Component Responsibilities

### 4.1 Server

The Server acts as the central coordinator of the application.

**Responsibilities:**
- Initialize and configure the required components.
- Manage the server lifecycle, including startup and shutdown.
- Coordinate communication between the networking, command execution, storage, and persistence components.
- Handle initialization failures and component cleanup.

**Should not:**
- Directly implement database operations.
- Parse network protocols.
- Manage individual TCP socket operations.

### 4.2 Networking Layer

The Networking Layer manages TCP communication between clients and the server.

**Responsibilities:**
- Create, bind, and listen on a TCP socket.
- Accept incoming client connections.
- Receive data from connected clients.
- Send responses back to clients.
- Handle connection termination and socket errors.
- Manage incomplete and fragmented data received over TCP.

**Should not:**
- Interpret database commands.
- Access or modify stored data directly.
- Implement RESP2 parsing logic.

### 4.3 Protocol Layer

The Protocol Layer handles communication protocol encoding and decoding.

It consists of two logical responsibilities:

**RESP2 Parser:**
- Convert incoming byte sequences into structured command arguments.
- Validate RESP2 message structure.
- Handle incomplete messages.
- Detect malformed protocol input.

**RESP2 Serializer:**
- Convert command results into valid RESP2 responses.
- Serialize successful results, errors, and null values.

**Should not:**
- Execute database commands.
- Access the storage engine.
- Manage TCP connections.

### 4.4 Command Execution Layer

The Command Execution Layer interprets parsed commands and coordinates their execution.

**Responsibilities:**
- Identify supported commands.
- Validate command names and argument counts.
- Convert command arguments into the required operation.
- Invoke the appropriate storage engine methods.
- Coordinate persistence for write operations.
- Return structured results to the protocol layer.

**Should not:**
- Handle raw network bytes.
- Perform socket operations.
- Directly manage the internal storage data structure.

### 4.5 Storage Engine

The Storage Engine is responsible for managing the database's in-memory data.

**Responsibilities:**
- Store key-value pairs.
- Retrieve values using keys.
- Delete existing keys.
- Check whether keys exist.
- Maintain the consistency of stored data.
- Provide a well-defined interface for database operations.

**Initial implementation:**
- String-based keys and values.
- `std::unordered_map` as the underlying storage data structure.

**Should not:**
- Handle network communication.
- Parse or serialize RESP2 messages.
- Interpret raw client commands.
- Perform file-based persistence directly.

### 4.6 Persistence Layer

The Persistence Layer manages the durable representation of database modifications.

**Responsibilities:**
- Append database write operations to an AOF file.
- Replay recorded operations during server startup.
- Handle file I/O errors.
- Support recovery from incomplete or corrupted log entries according to defined recovery rules.

**Should not:**
- Handle client connections.
- Parse incoming network requests.
- Directly expose persistence implementation details to the networking layer.

### 4.7 Component Interaction Rules

The following rules will guide interactions between components:

- The Networking Layer communicates with the Protocol Layer.
- The Protocol Layer communicates structured commands and responses rather than raw database operations.
- The Command Execution Layer is the primary interface between commands and the Storage Engine.
- The Persistence Layer is coordinated through the command execution or an appropriate database-level coordinator.
- The Server owns component initialization and lifecycle management.
- Internal implementation details should remain hidden behind well-defined interfaces.

These boundaries may evolve as implementation requirements become clearer, but changes should preserve clear ownership and separation of responsibilities.

## 5. Request Lifecycle

### 5.1 Overview

RedisLite processes client requests through a sequence of well-defined stages. Each stage is handled by the component responsible for that operation.

The general request lifecycle is:

1. Client establishes a TCP connection with the server.
2. Networking Layer receives incoming bytes.
3. Protocol Layer parses the incoming data into structured command arguments.
4. Command Execution Layer validates and dispatches the command.
5. Storage Engine performs the requested database operation.
6. Persistence Layer records modifications when required.
7. Protocol Layer serializes the operation result.
8. Networking Layer sends the response to the client.

### 5.2 SET Command Flow

Consider the following client command:

    SET username Vishnu

The request is processed as follows:

1. The client sends the command using the supported RESP2 format.
2. The Networking Layer receives the incoming bytes.
3. The RESP2 Parser extracts the command and its arguments.
4. The Command Execution Layer identifies `SET` and validates its arguments.
5. The Storage Engine inserts or updates the key-value pair.
6. The Persistence Layer records the write operation in the AOF file when persistence is enabled.
7. The command execution result is passed to the RESP2 Serializer.
8. The Networking Layer sends the serialized response to the client.

The operation should be acknowledged as successful only after the required persistence step succeeds, once AOF durability is implemented.

### 5.3 GET Command Flow

Consider the following client command:

    GET username

The request is processed as follows:

1. The client sends the command using the supported RESP2 format.
2. The Networking Layer receives the incoming bytes.
3. The RESP2 Parser extracts the command and its arguments.
4. The Command Execution Layer identifies `GET` and validates its arguments.
5. The Storage Engine searches for the requested key.
6. The result is returned to the Command Execution Layer.
7. The RESP2 Serializer converts the result into the appropriate protocol response.
8. The Networking Layer sends the response to the client.

If the key does not exist, the server returns a RESP2 null bulk string.

### 5.4 TCP Stream Handling

TCP provides a reliable byte stream rather than message-oriented communication.

Therefore, RedisLite must not assume that a single receive operation corresponds to exactly one complete client request.

The Networking and Protocol Layers must support:

- Partial requests received across multiple network reads.
- Multiple requests received in a single network read.
- Requests whose boundaries span multiple receive operations.
- Buffered processing of incomplete protocol messages.

The parser must preserve incomplete data until enough bytes are available to process a complete request.

### 5.5 Error Handling During Request Processing

Errors may occur at different stages of the request lifecycle.

Examples include:

- Invalid or malformed RESP2 messages.
- Unsupported commands.
- Incorrect command argument counts.
- Storage operation failures.
- Persistence or file I/O failures.
- Client disconnections and socket errors.

Each component is responsible for detecting and reporting errors within its own boundaries.

Where possible, errors should be converted into structured command results and serialized as RESP2 error responses.

Protocol-level failures that prevent reliable parsing may require the server to terminate the affected client connection.

### 5.6 Request Processing Guarantees

The initial implementation will aim to provide the following guarantees:

- Commands are processed in a predictable order within a client connection.
- Incomplete requests are not executed prematurely.
- Malformed requests do not cause undefined behavior.
- Failed operations return appropriate errors.
- Successful responses reflect the actual outcome of the requested operation.

## 6. Storage Design

### 6.1 Data Representation

The initial storage engine will use `std::unordered_map` to maintain key-value pairs in memory.

The database will initially support string-based keys and values.

```cpp
std::unordered_map<std::string, std::string> data;
```
## 7. Networking and Protocol Design

### 7.1 Networking

RedisLite will use TCP sockets for client-server communication.

The networking layer will be implemented using Linux POSIX socket APIs, without relying on networking frameworks initially.

Its responsibilities include:

- Creating and managing server sockets.
- Accepting client connections.
- Receiving and sending data.
- Handling connection errors and disconnections.

### 7.2 Communication Protocol

RedisLite will implement a subset of the RESP2 protocol for communication between clients and the server.

The protocol layer will:

- Parse incoming RESP requests into structured commands.
- Serialize command results into RESP responses.
- Handle incomplete and malformed requests.

### 7.3 TCP Stream Handling

TCP provides a continuous byte stream rather than separate messages.

Therefore, RedisLite must handle:

- Requests received across multiple reads.
- Multiple requests received in a single read.
- Incomplete requests that require additional data.

The networking and protocol layers will work together to process requests reliably.