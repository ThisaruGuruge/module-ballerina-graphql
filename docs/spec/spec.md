# Specification: Ballerina GraphQL Library

_Owners_: @shafreenAnfar @ThisaruGuruge @DimuthuMadushan @MohamedSabthar \
_Reviewers_: \
_Created_: 2022/01/06 \
_Updated_: 2026/12/09 \
_Edition_: Swan Lake \
_GraphQL Specification_: [October 2021](https://spec.graphql.org/October2021/)

## Introduction

This is the specification of the `ballerina/graphql` library of the [Ballerina language](https://ballerina.io). The library provides a GraphQL server, which produces GraphQL APIs from Ballerina service declarations, and a GraphQL client, which communicates with GraphQL APIs.

The specification describes the observable behaviour of the library. An implementation of the library conforms to the specification when it behaves as specified. Any deviation from the specification is a bug. Behaviour that the specification does not cover is a gap in the specification and is reported as a bug.

The released versions of the specification are available under the corresponding Git tags of the library repository. Changes to observable behaviour are recorded in the `changelog.md` of the library.

### Notation

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals. Sentences that state behaviour in the present tense, without these key words, are also normative.

The overview, notes and examples are informative. An example is placed under an `Example:` heading or introduced by "For example". Behaviour that is deliberately left open is marked _implementation-defined_ (the implementation chooses the behaviour) or _unspecified_ (users MUST NOT rely on the behaviour).

## Contents

- [1. Overview](#1-overview)
- [2. Terminology](#2-terminology)
- [3. Listener](#3-listener)
    - [3.1. Description](#31-description)
    - [3.2. Configuration](#32-configuration)
    - [3.3. Behaviour](#33-behaviour)
        - [3.3.1. Initialization](#331-initialization)
        - [3.3.2. Attaching a service](#332-attaching-a-service)
        - [3.3.3. Detaching a service](#333-detaching-a-service)
        - [3.3.4. Starting](#334-starting)
        - [3.3.5. Stopping](#335-stopping)
        - [3.3.6. WebSocket endpoint](#336-websocket-endpoint)
    - [3.4. Compile-time validation](#34-compile-time-validation)
    - [3.5. Errors](#35-errors)
    - [3.6. Interactions](#36-interactions)
- [4. Service](#4-service)
    - [4.1. Description](#41-description)
    - [4.2. Service forms](#42-service-forms)
        - [4.2.1. Service declaration](#421-service-declaration)
        - [4.2.2. Service type](#422-service-type)
        - [4.2.3. Service objects](#423-service-objects)
    - [4.3. Service configuration](#43-service-configuration)
    - [4.4. Behaviour](#44-behaviour)
        - [4.4.1. Service configuration lookup](#441-service-configuration-lookup)
        - [4.4.2. CORS](#442-cors)
    - [4.5. Compile-time validation](#45-compile-time-validation)
    - [4.6. Errors](#46-errors)
    - [4.7. Interactions](#47-interactions)
- [5. Schema generation](#5-schema-generation)
    - [5.1. Description](#51-description)
    - [5.2. Terminology used in this section](#52-terminology-used-in-this-section)
    - [5.3. Behaviour](#53-behaviour)
        - [5.3.1. Root types](#531-root-types)
        - [5.3.2. Field naming and hierarchical resource paths](#532-field-naming-and-hierarchical-resource-paths)
        - [5.3.3. Arguments](#533-arguments)
        - [5.3.4. Nullability and lists](#534-nullability-and-lists)
        - [5.3.5. Reachable types](#535-reachable-types)
        - [5.3.6. Documentation](#536-documentation)
        - [5.3.7. Schema export](#537-schema-export)
    - [5.4. Compile-time validation](#54-compile-time-validation)
    - [5.5. Errors](#55-errors)
    - [5.6. Interactions](#56-interactions)
- [6. Type system](#6-type-system)
    - [6.1. Scalars](#61-scalars)
        - [6.1.1. Built-in scalars](#611-built-in-scalars)
            - [6.1.1.1. Description](#6111-description)
            - [6.1.1.2. Behaviour](#6112-behaviour)
        - [6.1.2. ID scalar](#612-id-scalar)
            - [6.1.2.1. Description](#6121-description)
            - [6.1.2.2. Behaviour](#6122-behaviour)
            - [6.1.2.3. Compile-time validation](#6123-compile-time-validation)
    - [6.2. Objects](#62-objects)
        - [6.2.1. Description](#621-description)
        - [6.2.2. Behaviour](#622-behaviour)
        - [6.2.3. Compile-time validation](#623-compile-time-validation)
    - [6.3. Unions](#63-unions)
        - [6.3.1. Description](#631-description)
        - [6.3.2. Behaviour](#632-behaviour)
        - [6.3.3. Compile-time validation](#633-compile-time-validation)
    - [6.4. Enums](#64-enums)
        - [6.4.1. Description](#641-description)
        - [6.4.2. Behaviour](#642-behaviour)
    - [6.5. Input types](#65-input-types)
        - [6.5.1. Description](#651-description)
        - [6.5.2. Behaviour](#652-behaviour)
        - [6.5.3. Compile-time validation](#653-compile-time-validation)
    - [6.6. Interfaces](#66-interfaces)
        - [6.6.1. Description](#661-description)
        - [6.6.2. Behaviour](#662-behaviour)
        - [6.6.3. Compile-time validation](#663-compile-time-validation)
    - [6.7. Type identity](#67-type-identity)
    - [6.8. Compile-time validation](#68-compile-time-validation)
    - [6.9. Errors](#69-errors)
- [7. Request processing](#7-request-processing)
    - [7.1. Request transport](#71-request-transport)
        - [7.1.1. Description](#711-description)
        - [7.1.2. Behaviour](#712-behaviour)
        - [7.1.3. Errors](#713-errors)
        - [7.1.4. Interactions](#714-interactions)
    - [7.2. Processing phases](#72-processing-phases)
        - [7.2.1. Description](#721-description)
        - [7.2.2. Behaviour](#722-behaviour)
        - [7.2.3. Interactions](#723-interactions)
    - [7.3. Document syntax](#73-document-syntax)
        - [7.3.1. Description](#731-description)
        - [7.3.2. Behaviour](#732-behaviour)
        - [7.3.3. Errors](#733-errors)
    - [7.4. Operations](#74-operations)
        - [7.4.1. Description](#741-description)
        - [7.4.2. Behaviour](#742-behaviour)
        - [7.4.3. Errors](#743-errors)
    - [7.5. Document validation](#75-document-validation)
        - [7.5.1. Description](#751-description)
        - [7.5.2. Behaviour](#752-behaviour)
        - [7.5.3. Errors](#753-errors)
        - [7.5.4. Interactions](#754-interactions)
    - [7.6. Variables](#76-variables)
        - [7.6.1. Description](#761-description)
        - [7.6.2. Behaviour](#762-behaviour)
        - [7.6.3. Errors](#763-errors)
    - [7.7. Fragments](#77-fragments)
        - [7.7.1. Description](#771-description)
        - [7.7.2. Behaviour](#772-behaviour)
        - [7.7.3. Errors](#773-errors)
    - [7.8. Execution](#78-execution)
        - [7.8.1. Description](#781-description)
        - [7.8.2. Behaviour](#782-behaviour)
        - [7.8.3. Errors](#783-errors)
        - [7.8.4. Interactions](#784-interactions)
    - [7.9. Response formatting](#79-response-formatting)
        - [7.9.1. Description](#791-description)
        - [7.9.2. Behaviour](#792-behaviour)
        - [7.9.3. Interactions](#793-interactions)
- [8. Directives](#8-directives)
    - [8.1. `@skip` and `@include`](#81-skip-and-include)
        - [8.1.1. Description](#811-description)
        - [8.1.2. Behaviour](#812-behaviour)
        - [8.1.3. Errors](#813-errors)
    - [8.2. `@deprecated`](#82-deprecated)
        - [8.2.1. Description](#821-description)
        - [8.2.2. Behaviour](#822-behaviour)
        - [8.2.3. Compile-time validation](#823-compile-time-validation)
        - [8.2.4. Errors](#824-errors)
- [9. Errors](#9-errors)
    - [9.1. Error response format](#91-error-response-format)
        - [9.1.1. Description](#911-description)
        - [9.1.2. Configuration](#912-configuration)
        - [9.1.3. Behaviour](#913-behaviour)
        - [9.1.4. Errors](#914-errors)
        - [9.1.5. Interactions](#915-interactions)
    - [9.2. Service error handling](#92-service-error-handling)
        - [9.2.1. Description](#921-description)
        - [9.2.2. Behaviour](#922-behaviour)
        - [9.2.3. Errors](#923-errors)
        - [9.2.4. Interactions](#924-interactions)
    - [9.3. The `__addError` function](#93-the-__adderror-function)
        - [9.3.1. Description](#931-description)
        - [9.3.2. Behaviour](#932-behaviour)
        - [9.3.3. Interactions](#933-interactions)
- [10. Context](#10-context)
    - [10.1. Description](#101-description)
    - [10.2. Configuration](#102-configuration)
    - [10.3. Behaviour](#103-behaviour)
    - [10.4. Errors](#104-errors)
    - [10.5. Interactions](#105-interactions)
- [11. Field object](#11-field-object)
    - [11.1. Description](#111-description)
    - [11.2. Behaviour](#112-behaviour)
    - [11.3. Interactions](#113-interactions)
- [12. Interceptors](#12-interceptors)
    - [12.1. Description](#121-description)
    - [12.2. Configuration](#122-configuration)
    - [12.3. Behaviour](#123-behaviour)
    - [12.4. Compile-time validation](#124-compile-time-validation)
    - [12.5. Errors](#125-errors)
    - [12.6. Interactions](#126-interactions)
- [13. Subscriptions](#13-subscriptions)
    - [13.1. Description](#131-description)
    - [13.2. Configuration](#132-configuration)
    - [13.3. Connection and handshake](#133-connection-and-handshake)
    - [13.4. Connection lifecycle](#134-connection-lifecycle)
    - [13.5. Subscribe](#135-subscribe)
    - [13.6. Keep-alive](#136-keep-alive)
    - [13.7. Compile-time validation](#137-compile-time-validation)
    - [13.8. Errors](#138-errors)
    - [13.9. Interactions](#139-interactions)
- [14. File upload](#14-file-upload)
    - [14.1. Description](#141-description)
    - [14.2. Behaviour](#142-behaviour)
    - [14.3. Compile-time validation](#143-compile-time-validation)
    - [14.4. Errors](#144-errors)
    - [14.5. Interactions](#145-interactions)
- [15. Federation](#15-federation)
    - [15.1. Subgraph service](#151-subgraph-service)
        - [15.1.1. Description](#1511-description)
        - [15.1.2. Behaviour](#1512-behaviour)
        - [15.1.3. Compile-time validation](#1513-compile-time-validation)
        - [15.1.4. Errors](#1514-errors)
        - [15.1.5. Interactions](#1515-interactions)
    - [15.2. Entities](#152-entities)
        - [15.2.1. Description](#1521-description)
        - [15.2.2. Configuration](#1522-configuration)
        - [15.2.3. Behaviour](#1523-behaviour)
        - [15.2.4. Compile-time validation](#1524-compile-time-validation)
        - [15.2.5. Interactions](#1525-interactions)
    - [15.3. Entity resolution](#153-entity-resolution)
        - [15.3.1. Description](#1531-description)
        - [15.3.2. Behaviour](#1532-behaviour)
        - [15.3.3. Errors](#1533-errors)
    - [15.4. Service SDL](#154-service-sdl)
        - [15.4.1. Description](#1541-description)
        - [15.4.2. Behaviour](#1542-behaviour)
        - [15.4.3. Interactions](#1543-interactions)
- [16. DataLoader](#16-dataloader)
    - [16.1. DataLoader](#161-dataloader)
        - [16.1.1. Description](#1611-description)
        - [16.1.2. Configuration](#1612-configuration)
        - [16.1.3. Behaviour](#1613-behaviour)
        - [16.1.4. Errors](#1614-errors)
    - [16.2. Engaging DataLoaders with a service](#162-engaging-dataloaders-with-a-service)
        - [16.2.1. Description](#1621-description)
        - [16.2.2. Configuration](#1622-configuration)
        - [16.2.3. Behaviour](#1623-behaviour)
        - [16.2.4. Compile-time validation](#1624-compile-time-validation)
        - [16.2.5. Errors](#1625-errors)
        - [16.2.6. Interactions](#1626-interactions)
- [17. Caching](#17-caching)
    - [17.1. Server-side cache](#171-server-side-cache)
        - [17.1.1. Description](#1711-description)
        - [17.1.2. Configuration](#1712-configuration)
        - [17.1.3. Behaviour](#1713-behaviour)
        - [17.1.4. Compile-time validation](#1714-compile-time-validation)
        - [17.1.5. Errors](#1715-errors)
        - [17.1.6. Interactions](#1716-interactions)
    - [17.2. Cache invalidation](#172-cache-invalidation)
        - [17.2.1. Description](#1721-description)
        - [17.2.2. Behaviour](#1722-behaviour)
        - [17.2.3. Errors](#1723-errors)
    - [17.3. Document cache](#173-document-cache)
        - [17.3.1. Description](#1731-description)
        - [17.3.2. Configuration](#1732-configuration)
        - [17.3.3. Behaviour](#1733-behaviour)
        - [17.3.4. Errors](#1734-errors)
- [18. Validation limits](#18-validation-limits)
    - [18.1. Query depth](#181-query-depth)
        - [18.1.1. Description](#1811-description)
        - [18.1.2. Configuration](#1812-configuration)
        - [18.1.3. Behaviour](#1813-behaviour)
        - [18.1.4. Errors](#1814-errors)
        - [18.1.5. Interactions](#1815-interactions)
    - [18.2. Query complexity](#182-query-complexity)
        - [18.2.1. Description](#1821-description)
        - [18.2.2. Configuration](#1822-configuration)
        - [18.2.3. Behaviour](#1823-behaviour)
        - [18.2.4. Compile-time validation](#1824-compile-time-validation)
        - [18.2.5. Errors](#1825-errors)
        - [18.2.6. Interactions](#1826-interactions)
    - [18.3. Introspection](#183-introspection)
        - [18.3.1. Description](#1831-description)
        - [18.3.2. Configuration](#1832-configuration)
        - [18.3.3. Behaviour](#1833-behaviour)
        - [18.3.4. Errors](#1834-errors)
    - [18.4. Constraint validation](#184-constraint-validation)
        - [18.4.1. Description](#1841-description)
        - [18.4.2. Configuration](#1842-configuration)
        - [18.4.3. Behaviour](#1843-behaviour)
        - [18.4.4. Errors](#1844-errors)
        - [18.4.5. Interactions](#1845-interactions)
- [19. GraphiQL](#19-graphiql)
    - [19.1. GraphiQL client](#191-graphiql-client)
        - [19.1.1. Description](#1911-description)
        - [19.1.2. Configuration](#1912-configuration)
        - [19.1.3. Behaviour](#1913-behaviour)
        - [19.1.4. Errors](#1914-errors)
        - [19.1.5. Interactions](#1915-interactions)
- [20. Observability](#20-observability)
    - [20.1. Enabling observability](#201-enabling-observability)
        - [20.1.1. Description](#2011-description)
        - [20.1.2. Configuration](#2012-configuration)
        - [20.1.3. Behaviour](#2013-behaviour)
    - [20.2. Metrics](#202-metrics)
        - [20.2.1. Description](#2021-description)
        - [20.2.2. Behaviour](#2022-behaviour)
    - [20.3. Tracing](#203-tracing)
        - [20.3.1. Description](#2031-description)
        - [20.3.2. Behaviour](#2032-behaviour)
    - [20.4. Logging](#204-logging)
        - [20.4.1. Description](#2041-description)
        - [20.4.2. Behaviour](#2042-behaviour)
- [21. Client](#21-client)
    - [21.1. Initialisation](#211-initialisation)
        - [21.1.1. Description](#2111-description)
        - [21.1.2. Configuration](#2112-configuration)
        - [21.1.3. Behaviour](#2113-behaviour)
        - [21.1.4. Errors](#2114-errors)
        - [21.1.5. Interactions](#2115-interactions)
    - [21.2. Query and mutation operations](#212-query-and-mutation-operations)
        - [21.2.1. Description](#2121-description)
        - [21.2.2. Parameters](#2122-parameters)
        - [21.2.3. Behaviour](#2123-behaviour)
        - [21.2.4. Errors](#2124-errors)
        - [21.2.5. Interactions](#2125-interactions)
    - [21.3. Data binding](#213-data-binding)
        - [21.3.1. Description](#2131-description)
        - [21.3.2. Behaviour](#2132-behaviour)
        - [21.3.3. Compile-time validation](#2133-compile-time-validation)
        - [21.3.4. Errors](#2134-errors)
    - [21.4. Subscriptions](#214-subscriptions)
        - [21.4.1. Description](#2141-description)
        - [21.4.2. Configuration](#2142-configuration)
        - [21.4.3. Subscribing](#2143-subscribing)
        - [21.4.4. Events and stream termination](#2144-events-and-stream-termination)
        - [21.4.5. Ping and keep-alive](#2145-ping-and-keep-alive)
        - [21.4.6. Reconnection](#2146-reconnection)
        - [21.4.7. Errors](#2147-errors)
        - [21.4.8. Interactions](#2148-interactions)
    - [21.5. Closing the client](#215-closing-the-client)
        - [21.5.1. Description](#2151-description)
        - [21.5.2. Behaviour](#2152-behaviour)
        - [21.5.3. Errors](#2153-errors)
    - [21.6. Deprecated operations](#216-deprecated-operations)
        - [21.6.1. Description](#2161-description)
        - [21.6.2. Behaviour](#2162-behaviour)
        - [21.6.3. Errors](#2163-errors)
    - [21.7. Client error types](#217-client-error-types)
        - [21.7.1. Description](#2171-description)
        - [21.7.2. Error types](#2172-error-types)
- [22. Authentication and TLS](#22-authentication-and-tls)
    - [22.1. Declarative listener authentication](#221-declarative-listener-authentication)
        - [22.1.1. Description](#2211-description)
        - [22.1.2. Configuration](#2212-configuration)
        - [22.1.3. Behaviour](#2213-behaviour)
        - [22.1.4. Errors](#2214-errors)
        - [22.1.5. Interactions](#2215-interactions)
    - [22.2. Imperative authentication](#222-imperative-authentication)
        - [22.2.1. Description](#2221-description)
        - [22.2.2. Behaviour](#2222-behaviour)
        - [22.2.3. Errors](#2223-errors)
        - [22.2.4. Interactions](#2224-interactions)
    - [22.3. Client authentication](#223-client-authentication)
        - [22.3.1. Description](#2231-description)
        - [22.3.2. Configuration](#2232-configuration)
        - [22.3.3. Behaviour](#2233-behaviour)
        - [22.3.4. Errors](#2234-errors)
        - [22.3.5. Interactions](#2235-interactions)
    - [22.4. TLS and mutual TLS](#224-tls-and-mutual-tls)
        - [22.4.1. Description](#2241-description)
        - [22.4.2. Configuration](#2242-configuration)
        - [22.4.3. Behaviour](#2243-behaviour)
        - [22.4.4. Compile-time validation](#2244-compile-time-validation)
        - [22.4.5. Errors](#2245-errors)
        - [22.4.6. Interactions](#2246-interactions)
- [23. Security considerations](#23-security-considerations)
- [References](#references)

## 1. Overview

The `ballerina/graphql` library follows the code-first approach: the GraphQL schema is generated from Ballerina service declarations, so no schema document is required. A service declaration on a `graphql:Listener` defines the fields of the `Query` and `Mutation` root types with resource methods and remote methods, and the fields of the `Subscription` root type with `subscribe` resource methods. Ballerina records, service classes, unions, enums and scalar types define the other types of the schema.

A request is received by the listener over HTTP, or over WebSocket for subscriptions. It is parsed into a document, validated against the schema, and executed by calling the resource and remote methods. The result is returned as a GraphQL response. A compiler plugin validates the service declarations at compile time. The library also provides a client that sends operations to a GraphQL service, and optional features: interceptors, the context object, DataLoader, server-side caching, GraphQL federation subgraphs, file upload, GraphiQL and observability.

The library implements the [GraphQL specification (October 2021)](https://spec.graphql.org/October2021/). Where this document specifies behaviour that the GraphQL specification leaves open, this document is authoritative for the library.

## 2. Terminology

- **GraphQL service**: a service declaration, or a service object of type `graphql:Service`, that is attached to a `graphql:Listener`.
- **Resolver**: a resource method or remote method of a GraphQL service, or of a service type used as an object type, that defines a field.
- **Root type**: the `Query`, `Mutation` or `Subscription` type of a schema.
- **Field path**: the names of the fields from a root type to a field, for example `Query.profile.name`.
- **Document**: the text of a GraphQL request that defines operations and fragments.
- **Operation**: a `query`, `mutation` or `subscription` defined in a document. The **selected operation** is the operation that the request executes.
- **Response key**: the alias of a selected field, or its name when it has no alias.
- **Selection**: a field as written in a document, with its alias, arguments and subfields. A **subfield** is a selection nested in another selection.
- **Possible type**: an object type that can be returned for a field whose type is an interface or a union.
- **Syntax error**, **validation error**, **execution error**: an error found while parsing a document, while validating it, and while executing it, respectively. A **field error** is an execution error raised for a field. **Null propagation** is the replacement of a field that cannot be null by `null` in the nearest nullable ancestor.
- **Request error**: an error caused by a malformed HTTP request, as opposed to an error in the document.
- **Query depth**, **query complexity**: the measures defined in [18. Validation limits](#18-validation-limits).
- **Isolated object**: a service object or class instance that is declared `isolated` or that the compiler infers to be isolated.
- **Context**: the `graphql:Context` object that is shared by the resolvers and interceptors of one request, or of one subscription connection.
- **Interceptor**: a service object of type `graphql:Interceptor` that wraps the execution of fields. A **service interceptor** is configured for a service, a **field interceptor** for a resolver, and together they form an **interceptor chain**.
- **Subscription connection**: the WebSocket connection over which a client sends subscription operations. A **subscription identifier** identifies one active subscription on a connection. An **event** is one `next` message.
- **Ping** and **pong**: the GraphQL protocol messages of the subscription protocol, as distinct from WebSocket control frames.
- **Keep-alive**: the periodic exchange of ping and pong messages that detects a dead subscription connection.
- **Declarative authentication**: authentication configured with the `auth` field of the service configuration. **Imperative authentication**: authentication written in the context initialiser, or in the resolvers, using handler objects.
- **Authentication failure**: the request carries no valid credentials (unauthenticated). **Authorisation failure**: the credentials are valid but lack the required scopes (forbidden).
- **Data binding**: the conversion of the `data` of a response to a target type by the client.
- **Subgraph**, **entity**, **representation**, **reference resolver**: the federation concepts defined in [15. Federation](#15-federation).
- **DataLoader**, **batch load function**, **prefetch method**: the concepts defined in [16. DataLoader](#16-dataloader).
- **Cache entry**, **cache key**, **document cache**: the concepts defined in [17. Caching](#17-caching).

## 3. Listener

### 3.1. Description

A `graphql:Listener` hosts GraphQL services (see [4. Service](#4-service)) over HTTP. It wraps an `http:Listener` and, when a hosted service declares subscription fields, a `websocket:Listener` on the same HTTP listener.

### 3.2. Configuration

The listener is constructed from a port number or an existing `http:Listener`, and an optional `ListenerConfiguration`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `listenTo` | `int\|http:Listener` | Required | A port number, or an existing `http:Listener`. A port number is not validated at construction. When it is an `http:Listener`, that listener is used as it is and `configuration` has no effect. |
| `configuration` | `ListenerConfiguration` | all fields at their defaults | Used only when `listenTo` is a port number, to create the underlying `http:Listener` when the first service is attached. It is cloned at construction. |

`ListenerConfiguration` includes all fields of `http:ListenerConfiguration`, unchanged. The meaning of each field, its special values and its out-of-range handling are those of the HTTP library. The defaults observed with the `ballerina/http` version that `ballerina/graphql` 1.19.2 resolves are:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `host` | `string` | `"0.0.0.0"` | Bind address of the underlying HTTP listener. |
| `httpVersion` | `http:HttpVersion` | `"2.0"` | HTTP version of the underlying HTTP listener. It is overridden with `"1.1"` when the first attached service has subscription fields (see [3.3.2. Attaching a service](#332-attaching-a-service)). |
| `timeout` | `decimal` | `60` | Idle timeout of a connection, in seconds. |
| `secureSocket` | `ListenerSecureSocket?` | `()` | TLS configuration. `()` serves plain HTTP. See [22. Authentication and TLS](#22-authentication-and-tls). |
| `requestLimits` | `RequestLimitConfigs` | `{maxUriLength: 4096, maxHeaderSize: 8192, maxEntityBodySize: -1}` | Request size limits. A request body larger than `maxEntityBodySize` is rejected with status `413`; `-1` means no limit. |
| `gracefulStopTimeout` | `decimal` | `0` | Grace period of `gracefulStop`, as defined by the HTTP library. |
| `server` | `string?` | `()` | Value of the `server` response header, as defined by the HTTP library. |
| `http1Settings` | `ListenerHttp1Settings` | `{keepAlive: "AUTO", maxPipelinedRequests: 10}` | HTTP/1.x settings. |
| `socketConfig` | `ServerSocketConfig` | `{soBackLog: 100, connectTimeOut: 15, receiveBufferSize: 1048576, sendBufferSize: 1048576, tcpNoDelay: true, socketReuse: true, keepAlive: false}` | Socket options. |
| `http2InitialWindowSize` | `int` | `65535` | HTTP/2 flow-control window. |
| `http2MaxActiveStreams` | `int` | `100` | Maximum concurrent HTTP/2 streams. |
| `minIdleTimeInStaleState` | `int` | `300` | As defined by the HTTP library. |
| `timeBetweenStaleEviction` | `int` | `30` | As defined by the HTTP library. |

### 3.3. Behaviour

#### 3.3.1. Initialization

1. Construction stores `listenTo` and a clone of `configuration`. It does not create an `http:Listener` and does not open a port.
2. Construction does not validate `listenTo`: a port outside `0..65535` is accepted. The failure is reported when the listener is started (see [3.3.4. Starting](#334-starting)).
3. When `listenTo` is a port number, the underlying `http:Listener` is created by the first successful attach, using `configuration`. When `listenTo` is an `http:Listener`, that listener is the underlying listener.

#### 3.3.2. Attaching a service

1. `attach` takes a GraphQL service and an optional name, `string`, `string[]` or `()`, that is the base path of the service on the underlying HTTP listener.
2. The name is interpreted as follows. `()` and the empty string select the root path `/`. A string is split at `/`; empty segments, including a leading or trailing `/`, are ignored, so `"graphql"`, `"/graphql"` and `"graphql/"` select `/graphql`, and `"a//b"` selects `/a/b`. Each element of an array is one path segment, and `["x", "y"]` selects `/x/y`. A backslash in a segment is removed (`"he\\-llo"` selects `/he-llo`).
3. If the service has no service configuration, `attach` returns an `Error` with message `Service configuration not found`. A service object is without service configuration when the compiler plugin did not process it, for example when the object constructor expression is the returned value of a function, instead of the initializer of a variable or object field of type `graphql:Service` (see [4.2.3. Service objects](#423-service-objects)).
4. `attach` creates the engine of the service from its generated schema. A failure of the engine creation, such as an invalid `maxQueryDepth` (see [18. Document validation limits](#18-validation-limits)), is returned as an `Error` and the service is not attached.
5. If the generated schema has a `Subscription` root type (see [5.3.1. Root types](#531-root-types)), the following apply:
    1. When `listenTo` is a port number and the underlying `http:Listener` is created by this attach, its `httpVersion` is set to `"1.1"` irrespective of `configuration`, and a warning `GraphQL is using HTTP 1.1 since the schema contains a subscription type` is logged.
    2. When the underlying `http:Listener` already exists, whether it was passed as `listenTo` or created by an earlier attach, its `httpVersion` MUST be `"1.1"` or `"1.0"`. Otherwise `attach` returns an `Error` with message `GraphQL subscriptions are only supported over HTTP/1.1 or HTTP/1.0. Found <version>`, and the service is not attached.
    3. A `websocket:Listener` on the underlying `http:Listener` is created if the listener has none, and a WebSocket service is attached at the same name.
6. The HTTP service of the GraphQL service is attached to the underlying `http:Listener` at the name. If the HTTP listener rejects the attach, such as when another service holds the same base path, `attach` returns an `Error` with message `Error occurred while attaching the HTTP service` whose cause is the HTTP error. The service already attached at that base path keeps serving.
7. When the service configuration enables GraphiQL (see [19. GraphiQL](#19-graphiql)), a further HTTP service is attached at the GraphiQL path.
8. Several services can be attached to one listener, each at a different name.
9. `attach` can be called before or after the listener is started. A service attached after the start is served without restarting the listener.
10. A service can be attached to more than one listener. The two attachments are independent.

#### 3.3.3. Detaching a service

1. `detach` removes the HTTP service, the WebSocket service, if any, and the GraphiQL service, if any, of the given service from the listener. A later request to the base path of the service receives status `404` from the HTTP layer.
2. `detach` of a service that is not attached returns `()`.
3. `detach` does not stop the listener or affect other services.
4. When a service is attached to more than one listener, `detach` on a listener removes the service from that listener only.

#### 3.3.4. Starting

1. `start` starts the underlying `http:Listener`, and then the `websocket:Listener` if there is one.
2. `start` on a listener to which no service has been attached returns an `Error` with message `HTTP listener is not initialized`.
3. If the underlying listener cannot be started, such as when the port is in use or outside the valid range, `start` returns an `Error`.
4. `start` on a started listener returns `()`.
5. `start` after the listener was stopped returns `()`, and the services attached before the stop are served again. (The release serves no attached service after a restart, see finding A3.)

#### 3.3.5. Stopping

1. `gracefulStop` stops the underlying listeners and lets already accepted requests complete, subject to `gracefulStopTimeout`. `immediateStop` stops them without waiting.
2. After either returns, new connections to the port are refused.
3. `gracefulStop` and `immediateStop` return `()` when the listener was never started, when no service was ever attached, and when the listener is already stopped.
4. When `listenTo` is an `http:Listener`, stopping the GraphQL listener stops only the GraphQL services attached through it; other services hosted on that `http:Listener` keep running. (The release stops the `http:Listener`, so every other service hosted on it becomes unreachable, see finding A5.)
5. A failure reported by an underlying listener while stopping is returned as an `Error` whose cause is the original error.

#### 3.3.6. WebSocket endpoint

1. A WebSocket endpoint exists at the name of a service if and only if its schema has a `Subscription` root type.
2. The WebSocket handshake succeeds only when the client offers the sub-protocol `graphql-transport-ws`. A handshake without a sub-protocol is rejected with status `400`, and one that offers only another sub-protocol, such as `graphql-ws`, fails.
3. A WebSocket request to a service without a `Subscription` root type does not succeed. The response status is _unspecified_.
4. The message protocol on the connection is specified in [13. Subscriptions](#13-subscriptions).

### 3.4. Compile-time validation

| Code | Severity | Condition |
|---|---|---|
| `GRAPHQL_109` | Error | A `graphql:Listener` is initialized with two or more arguments and the first argument, positional or named `listenTo`, is a variable, or a field access, whose type is not `int`. A first argument of any other expression form is not checked. |

### 3.5. Errors

| Condition | Result |
|---|---|
| `start` with no attached service | Returned `Error`, message `HTTP listener is not initialized`. |
| Service without service configuration | `attach` returns `Error`, message `Service configuration not found`. |
| Subscription service on an HTTP listener with a version other than `1.1` or `1.0` | `attach` returns `Error`, message `GraphQL subscriptions are only supported over HTTP/1.1 or HTTP/1.0. Found <version>`. |
| Base path already taken | `attach` returns `Error`, message `Error occurred while attaching the HTTP service`, cause is the HTTP error. |
| Creating the underlying HTTP listener fails | `attach` returns `Error`, message `HTTP listener initialization failed`, cause is the HTTP error. |
| Creating the WebSocket listener fails | `attach` returns `Error`, message `Websocket listener initialization failed`. |
| Attaching the WebSocket service or the GraphiQL service fails | `attach` returns `Error`, message `Error occurred while attaching the WebSocket service` or `Error occurred while attaching the GraphiQL endpoint`. |
| Detaching an underlying service fails | `detach` returns `Error`, message `Error occurred while detaching the service` or `Error occurred while detaching the websocket service`. |
| Starting an underlying listener fails | `start` returns `Error`, message `Error occurred while starting the service` or `Error occurred while starting the websocket service`. |
| Stopping an underlying listener fails | `gracefulStop` or `immediateStop` returns `Error`, message `Error occurred while stopping the HTTP listener`, `Error occurred while stopping the WebSocket listener` or `Error occurred while stopping the service`. |

The error type of every row is `graphql:Error`. The messages are _implementation-defined_.

### 3.6. Interactions

- The listener serves each service through the HTTP library. Routing of the base path, the handling of HTTP methods other than the ones in [7. Request processing](#7-request-processing), and TLS are those of the HTTP library.
- The `cors` field of the service configuration applies to the HTTP service created by `attach` (see [4.4.2. CORS](#442-cors)).
- A listener passed as `listenTo` can also host services of other libraries, subject to rule 3.3.5/r4.

### 3.7. Example: Base path names

The following listener serves the service at `/a/b` (rule 3.3.2/r2), and `detach` removes it (rule 3.3.3/r1).

```ballerina
import ballerina/graphql;

public function main() returns error? {
    graphql:Listener l = check new (9090);
    graphql:Service s = service object {
        resource function get hi() returns string => "hi";
    };
    check l.attach(s, "a//b");
    check l.'start();
    check l.detach(s);
    check l.gracefulStop();
}
```

### 3.8. Example: Subscription on an HTTP/2 listener

The first attach creates the underlying listener with the default `httpVersion` `"2.0"`, and the second one is rejected (rule 3.3.2/r5.2). Reversing the two attaches succeeds, because the listener is created with `"1.1"` (rule 3.3.2/r5.1).

```ballerina
import ballerina/graphql;

public function main() returns error? {
    graphql:Listener l = check new (9090);
    graphql:Service q = service object {
        resource function get hi() returns string => "hi";
    };
    graphql:Service s = service object {
        resource function get hi() returns string => "hi";
        resource function subscribe ticks() returns stream<int> => [1, 2].toStream();
    };
    check l.attach(q, "q");
    graphql:Error? e = l.attach(s, "s");
    // e is a graphql:Error
}
```

## 4. Service

### 4.1. Description

A GraphQL service is a Ballerina service whose resource methods and remote methods define a GraphQL schema (see [5. Schema generation](#5-schema-generation)). It is attached to a `graphql:Listener`, either by a service declaration or by calling `attach` on the listener.

### 4.2. Service forms

#### 4.2.1. Service declaration

1. A service declaration whose listener expression has type `graphql:Listener` is a GraphQL service. The service type descriptor, as in `service graphql:Service /g on l`, is optional.
2. The base path is a sequence of path segments, each introduced by `/`. Each segment is an identifier or a string literal. A declaration without a base path, `service on l`, is served at `/`.
3. A base path MUST start with `/`. A name without a leading `/` is a service type descriptor, not a base path.
4. A backslash escape in an identifier segment is removed, so `/hello\-graphql` is served at `/hello-graphql`. A string literal segment may contain `/`, so `"str/lit"` is served at `/str/lit`.
5. A request matches a service when its path equals the base path, apart from a trailing `/`. The match is case-sensitive, and a path with further segments does not match.
6. Several service declarations may share one listener, if their base paths differ.

#### 4.2.2. Service type

1. `graphql:Service` is a distinct service object type without members. The members of a GraphQL service are validated by the compiler plugin (see [5.4. Compile-time validation](#54-compile-time-validation) and [6.8. Compile-time validation](#68-compile-time-validation)).

#### 4.2.3. Service objects

1. A service object value of type `graphql:Service` can be attached with `attach`. It is a GraphQL service when its object constructor expression is the initializer of a module-level variable, a local variable or an object field whose declared type is `graphql:Service`.
2. A service object created in any other way, such as one returned directly from a function, is not processed by the compiler plugin, and `attach` of it returns an `Error` (see 3.3.2/r3).
3. The base path of a service object is the name passed to `attach` (see rule 3.3.2/r2).

### 4.3. Service configuration

The `graphql:ServiceConfig` annotation applies to a service. An omitted annotation, and an omitted field, take the default of the table.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `maxQueryDepth` | `int` | absent | Maximum query depth. See [18. Document validation limits](#18-validation-limits). |
| `auth` | `ListenerAuthConfig[]` | absent | Authentication and authorization. See [22. Authentication and TLS](#22-authentication-and-tls). |
| `contextInit` | `ContextInit` | a function that creates an empty context | See [10. Context](#10-context). |
| `cors` | `CorsConfig` | absent, treated as `{}` | See [4.4.2. CORS](#442-cors). |
| `graphiql` | `Graphiql` | `{enabled: false, path: "graphiql", printUrl: true}` | See [19. GraphiQL](#19-graphiql). |
| `schemaString` | `string` | `""` | Set by the compiler plugin. A user-supplied value is a compile error (`GRAPHQL_148`). |
| `interceptors` | `Interceptor\|Interceptor[]` | `[]` | See [12. Interceptors](#12-interceptors). |
| `introspection` | `boolean` | `true` | See [18. Document validation limits](#18-validation-limits). |
| `validation` | `boolean` | `true` | See [18. Document validation limits](#18-validation-limits). |
| `cacheConfig` | `ServerCacheConfig` | absent | See [17. Caching](#17-caching). |
| `fieldCacheConfig` | `ServerCacheConfig?` | `()` | Set by the compiler plugin from the field-level `cacheConfig` values. A user-supplied value is a compile error (`GRAPHQL_148`). |
| `queryComplexityConfig` | `QueryComplexityConfig` | absent | See [18. Document validation limits](#18-validation-limits). |
| `documentCacheConfig` | `DocumentCacheConfig` | absent | See [17. Caching](#17-caching). |
| `keepAlive` | `ServerKeepAliveConfig` | `{enabled: true, pingInterval: 15, pongTimeout: 15}` | See [13. Subscriptions](#13-subscriptions). |

The `graphql:ResourceConfig` annotation applies to a resolver method and `graphql:InterceptorConfig` to an interceptor class. Their fields are specified in [12. Interceptors](#12-interceptors), [16. DataLoader](#16-dataloader), [17. Caching](#17-caching) and [18. Document validation limits](#18-validation-limits). The `graphql:ID` annotation is specified in [6.1.2. ID scalar](#612-id-scalar).

### 4.4. Behaviour

#### 4.4.1. Service configuration lookup

1. The compiler plugin writes the generated schema into `schemaString` of every GraphQL service it processes. `attach` reads the service configuration, including the schema, and returns an `Error` when it is missing (see 3.3.2/r3).

#### 4.4.2. CORS

1. The `cors` configuration is applied to the HTTP service of the GraphQL service, and to its GraphiQL service.
2. A request carrying an `Origin` that the configuration allows receives the matching `access-control-*` response headers. A request whose `Origin` is not allowed receives none, and the request is still processed.
3. A preflight `OPTIONS` request is answered by the HTTP layer with status `204`.
4. Without `cors`, the defaults of `http:CorsConfig` apply, and no `access-control-allow-origin` header is sent for a request with an `Origin`.

### 4.5. Compile-time validation

| Code | Severity | Condition |
|---|---|---|
| `GRAPHQL_107` | Error | A service declaration lists more than one listener. |
| `GRAPHQL_148` | Error | A `ServiceConfig` annotation sets `schemaString` or `fieldCacheConfig`. |

> **Note:** `GRAPHQL_107` is reported only for a service declaration. Attaching one service object to several listeners with `attach` is not a compile-time error (rule 3.3.2/r10).

### 4.6. Errors

The errors of `attach` are in [3.5. Errors](#35-errors).

### 4.7. Interactions

- The schema of the service is generated from the members of the service and the types they refer to (see [5. Schema generation](#5-schema-generation)).
- Detaching the service from its listener does not alter its service configuration (see 3.3.3/r1).

### 4.8. Example: Base paths

The services are served at `/`, `/hello-graphql`, `/str/lit` and `/graphql` (rules 4.2.1/r2 to r4), and a request to `/GraphQL` does not match (rule 4.2.1/r5).

```ballerina
import ballerina/graphql;

listener graphql:Listener l = new (9090);

service on l {
    resource function get r() returns string => "root";
}

service /hello\-graphql on l {
    resource function get r() returns string => "a";
}

service "str/lit" on l {
    resource function get r() returns string => "b";
}

service graphql:Service /graphql on l {
    resource function get r() returns string => "c";
}
```

### 4.9. Example: Service object

The service object is a GraphQL service because it initializes a variable of type `graphql:Service` (rule 4.2.3/r1).

```ballerina
import ballerina/graphql;

graphql:Service greeter = service object {
    resource function get greeting() returns string => "Hello";
};

public function main() returns error? {
    graphql:Listener l = check new (9090);
    check l.attach(greeter, "graphql");
    check l.'start();
}
```

## 5. Schema generation

### 5.1. Description

The compiler plugin validates each GraphQL service and generates its GraphQL schema from the service and the types reachable from it. The schema is stored in the service configuration, and it is the schema answered by introspection.

### 5.2. Terminology used in this section

A _resolver_ is a `resource` or `remote` method of a GraphQL service, or a `resource` method of a type reachable from it, that defines a field. A _root type_ is one of `Query`, `Mutation` and `Subscription`. The _field path_ of a field is the dot-joined names from the root type, such as `Query.profile.name`.

### 5.3. Behaviour

#### 5.3.1. Root types

1. The generated schema always has the root type `Query`. Its fields are the resource methods with the accessor `get` of the service.
2. The schema has the root type `Mutation` if and only if the service has at least one `remote` method. Its fields are the remote methods, named by the method name. Otherwise `__schema.mutationType` is `null`.
3. The schema has the root type `Subscription` if and only if the service has at least one resource method with the accessor `subscribe`. Otherwise `__schema.subscriptionType` is `null`.
4. A service MUST have at least one resource method with the accessor `get`. This applies to every service declaration and service object, including one that has remote methods only.
5. The accessors of the resource methods of the service are `get` and `subscribe`. A resource method with another accessor is rejected.
6. A `subscribe` resource method MUST have a path of exactly one segment, and MUST return a `stream`. The stream may be wrapped in a union with `error` and `()`. The type of the stream elements is the type of the field, and the stream itself does not appear in the schema.
7. Members of the service that are neither resource methods nor remote methods do not define fields.
8. The names of fields are not prefixed by `__`.
9. The order of the fields of a type in the introspection result is _unspecified_.

#### 5.3.2. Field naming and hierarchical resource paths

1. The name of a field is the name of the resource method path segment, or of the remote method, after removing escape characters. The method `'type` defines the field `type`, and `\u{0076}ersion` defines `version`.
2. A resource path of several segments defines nested object types. Every segment but the last defines a field whose type is a non-null object type with the name of the segment, and the description `auto-generated type from hierarchical resource path`. The last segment defines the field with the type of the return value.
3. The name of an intermediate object type is the name of its segment only, and it does not include the names of the segments before it. Two intermediate segments with the same name, in the same or in different types, therefore denote the same schema type, which has the fields of both. A query that selects a field through a type that does not provide it in the service class is _unspecified_.
4. A path that is both a resource of its own and a prefix of another resource of the same type, such as `get profile` and `get profile/name`, is _unspecified_.
5. A resource path MUST NOT contain a path parameter or a rest parameter, and MUST NOT be `.`.
6. An intermediate path segment may be used in the root service and in a service class.

#### 5.3.3. Arguments

1. Every parameter of a resolver defines an argument of the field, named by the parameter name after removing escape characters, with the exception of the parameters of the types `graphql:Context` and `graphql:Field`.
2. The type of the argument is specified in [6.5. Input types](#65-input-types). A parameter with a default value defines an argument with a default value (see 6.5.2/r6 and 6.5.2/r7).

#### 5.3.4. Nullability and lists

1. The type of a field is non-null, unless the declared type is a union with `()`, or is an optional record field (`T f?`), in which case it is nullable.
2. A member of type `error` in a union is not part of the type of the field. `T|error` is the type of `T`, and `T|error|()` is the nullable type of `T`.
3. An array type defines a list whose element type is defined by the member type, and wrapped as non-null in the same way. `int[]` is `[Int!]!`, `int?[]` is `[Int]!`, `string[]?` is `[String!]` and `string?[]?` is `[String]`.
4. A `table<T>` return type defines the list `[T!]!`.

#### 5.3.5. Reachable types

1. A type appears in the schema if and only if it is reachable from a root type through the types of fields and arguments. A distinct service object type that no field returns, and a class that only implements such a type, are not part of the schema.
2. Every schema has the introspection types, the scalar types that are used, and the directives `@include`, `@skip` and `@deprecated`.

#### 5.3.6. Documentation

1. The description of the service declaration, taken from its doc comment, is the `description` of `__schema`. The doc comment of a service object variable is _unspecified_.
2. The description of a field is the description text of the doc comment of its resolver. The description of an argument is the `+ <parameter>` line of the doc comment of the resolver.
3. The description of an object, input object or enum type is the description text of its type definition or service class. The description of an enum member is the description text of its doc comment.
4. The description of a field of an object type that is a record is the `+ <field>` line of the doc comment of the record type definition. A doc comment on the record field itself is not used. The description of a field of an input object is the doc comment on the input record field.
5. The text of a description can end with a line terminator, and it is _implementation-defined_.
6. Deprecation is specified in [8. Directives](#8-directives).

#### 5.3.7. Schema export

1. When the package is built with the build option `--export-endpoints`, the compiler plugin writes one `.graphql` file in the SDL form of the generated schema of every GraphQL service declaration, and an `endpoints.yaml` that lists the services with their port, base path and schema file, to the `artifact` directory of the target directory.
2. Services that are service objects are not exported.
3. The names of the written files are _implementation-defined_.
4. When the compiler of the distribution does not support endpoint metadata, the warning `WARNING_211` is reported.

### 5.4. Compile-time validation

| Code | Severity | Condition |
|---|---|---|
| `GRAPHQL_104` | Error | A field has no return type or returns only `()`. |
| `GRAPHQL_105` | Error | The return type is a union whose members are only `error` and `()`. |
| `GRAPHQL_106` | Error | A resource method of a type reachable from a field has an accessor other than `get`. |
| `GRAPHQL_108` | Error | The return type of a field is `error` alone. |
| `GRAPHQL_111` | Error | A field name, a record field name of a returned record, or an intermediate path segment begins with `__`. |
| `GRAPHQL_112` | Error | The type of a field is `any` or `anydata`. |
| `GRAPHQL_113` | Error | A service, a service class or an interface object type has no resource method with the accessor `get`. |
| `GRAPHQL_117` | Error | A resource path contains a path parameter or a rest parameter. |
| `GRAPHQL_118` | Error | A resource path is of another kind, such as `.`. |
| `GRAPHQL_124` | Error | A `subscribe` resource has a path of several segments. |
| `GRAPHQL_125` | Error | A `subscribe` resource does not return a `stream`, after removing `error` and `()` from its return type. |
| `GRAPHQL_126` | Error | A resource method of the service has an accessor other than `get` and `subscribe`. |
| `GRAPHQL_127` | Error | The generated schema cannot be written to the source. |
| `WARNING_211` | Warning | Endpoint metadata export is not supported by the distribution. |

### 5.5. Errors

Schema generation has no run-time errors of its own. A failure of the engine creation during attach is returned by `attach` (see 3.3.2/r4).

### 5.6. Interactions

- The schema is used by validation and execution of every operation (see [7. Request processing](#7-request-processing)).
- Interceptors, caching, DataLoader and Federation add or consume schema information as specified in their sections.

### 5.7. Example: Hierarchical resource path

The service has the root field `profile` of the generated type `profile`, which has the field `name` and the field `address` of the generated type `address` (rules 5.3.2/r2 and 5.3.2/r3).

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get profile/address/city() returns string => "Albuquerque";
    resource function get profile/name() returns string => "Walter White";
}
```

### 5.8. Example: Rejected root accessor

The method is rejected with `GRAPHQL_126` (rule 5.3.1/r5).

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get ok() returns string => "ok";
    resource function post greeting() returns string => "no";
}
```

## 6. Type system

### 6.1. Scalars

#### 6.1.1. Built-in scalars

##### 6.1.1.1. Description

The scalar types are `Int`, `Float`, `String`, `Boolean` and `Decimal`, and `ID` (see [6.1.2. ID scalar](#612-id-scalar)).

##### 6.1.1.2. Behaviour

1. The scalar types map to the Ballerina types `int` (`Int`), `float` (`Float`), `string` (`String`), `boolean` (`Boolean`) and `decimal` (`Decimal`).
2. `Int` has the range of `int`, 64 bits.
3. An argument literal of type `Int` MUST be an integer literal. A float literal, even one with an integer value such as `5.0`, a string and a value outside the range of `int` are rejected with an error response and no execution.
4. An argument literal of type `Float` is an integer or float literal. An integer literal is converted to `float`. A string is rejected.
5. An argument literal of type `Decimal` is an integer or float literal. A string is rejected.
6. An argument literal of type `String` MUST be a string. An integer is rejected. The string may contain any Unicode characters.
7. An argument literal of type `Boolean` MUST be `true` or `false`. An integer is rejected.
8. A single value is not accepted for an argument of a list type; the argument MUST be a list.
9. `null` is accepted only by nullable arguments.
10. The `float` values `NaN` and infinities are not representable in JSON. The representation of such a result is _unspecified_, and the response body is valid JSON.
11. The types `byte`, `json`, `xml`, `map` (as a return type), tuples and `stream` (outside subscriptions) cannot be the types of fields and are rejected with `GRAPHQL_102`. `any` and `anydata` are rejected with `GRAPHQL_112`. The langlib subtypes `int:Signed32` and `string:Char`, and every type alias of a primitive type, are rejected with `GRAPHQL_139`.

#### 6.1.2. ID scalar

##### 6.1.2.1. Description

The `ID` scalar identifies an object. It is declared by the `graphql:ID` annotation on a record field, a parameter or a return type.

##### 6.1.2.2. Behaviour

1. A field, argument or input field annotated with `graphql:ID` has the type `ID`, with the nullability of the annotated type, irrespective of its Ballerina type. An annotated array defines a list of `ID`.
2. The annotated type is `int`, `string`, `float`, `decimal`, `uuid:Uuid`, an array of those, or a union of those with `()`.
3. An `ID` argument accepts a string literal or an integer literal. The value is converted to the annotated Ballerina type: an integer literal converts to `string`, `int`, `float` and `decimal`, and a string converts to `string` and, if it contains a valid number, to the numeric types.
4. An `ID` argument value that cannot be converted, such as a float literal or a non-numeric string for `int`, produces an error response with the message `ID cannot represent non ID value: <value>`, and the field is not executed.
5. A returned `ID` value is serialized according to its Ballerina type: a `string` is a JSON string and an `int` is a JSON number.
6. A `uuid:Uuid` `ID` argument is a string that contains the JSON representation of the `uuid:Uuid` record. The serialization of a returned `uuid:Uuid` is _unspecified_.

##### 6.1.2.3. Compile-time validation

| Code | Severity | Condition |
|---|---|---|
| `GRAPHQL_140` | Error | `graphql:ID` annotates a type that is not one of those of rule 6.1.2.2/r2. |

##### 6.1.2.4. Example: ID arguments

The argument `id` has type `ID!` (rule 6.1.2.2/r1). Both `id: 5` and `id: "5"` convert to `5` (rule 6.1.2.2/r3), and the field returns the JSON number `5` (rule 6.1.2.2/r5).

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get byId(@graphql:ID int id) returns @graphql:ID int => id;
}
```

### 6.2. Objects

#### 6.2.1. Description

An object type is a record type or a service class. Each defines the fields of the object.

#### 6.2.2. Behaviour

1. A record type definition defines an object type with the name of the type, and one field per record field. A closed record and an open record are both accepted, and the rest field is not a field. The fields included by type inclusion are fields of the object.
2. An optional record field (`T f?`) and a field of a nullable type define a nullable field (see 5.3.4/r1).
3. A record field of type `map<T>` defines a field of type `T` with the required `String!` argument `key`, described as `[auto-generated]: The key of the value required from a map`. The value is the member of the map with the given key. Other `map` types cannot be returned.
4. A service class, whether `distinct` or not, defines an object type with the name of the class, and one field per resource method. Resource methods may have parameters, which define arguments (see 5.3.3/r1). Methods that are not resource methods are not fields.
5. A service class and an interface type reachable from a field MUST NOT have `remote` methods.
6. An object type MUST have at least one field. An empty record is rejected.
7. An object type MUST have a name. An anonymous record type, a record alias and an alias of a primitive type are rejected.
8. A class that is not a service class cannot be returned.
9. A type may refer to itself, directly or through other types.
10. A record type used as an object type MUST NOT be used as an input type in the same service. Two record types with different names are different types, even if their fields are the same.

#### 6.2.3. Compile-time validation

| Code | Severity | Condition |
|---|---|---|
| `GRAPHQL_101` | Error | A service class or an interface object type reachable from a field has a `remote` method. |
| `GRAPHQL_102` | Error | The type of a field, a record field or a stream element is not supported (see 6.1.1.2/r11), or is an anonymous object type. |
| `GRAPHQL_114` | Error | A record type returned by a field is used as an input type in the service. |
| `GRAPHQL_130` | Error | An anonymous record type is the type of a field. |
| `GRAPHQL_132` | Error | A returned class is not a service class. |
| `GRAPHQL_139` | Error | A record type alias, or an alias of a primitive type, is used as the type of a field or argument. |
| `GRAPHQL_146` | Error | A record type returned by a field has no fields. |

#### 6.2.4. Example: Object types

The type `Person` has the fields `name` and `nick` (nullable, rule 6.2.2/r2) and `tags` with the argument `key` (rule 6.2.2/r3). The class `Svc` has the field `x` with the argument `a` (rule 6.2.2/r4).

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get person() returns Person => {name: "p", tags: {a: "x"}};
    resource function get svc() returns Svc => new;
}

type Person record {|
    string name;
    string nick?;
    map<string> tags;
|};

service class Svc {
    resource function get x(int a) returns string => "";
}
```

### 6.3. Unions

#### 6.3.1. Description

A union type is a Ballerina union of service classes.

#### 6.3.2. Behaviour

1. A union return type whose members, after removing `error` and `()`, are two or more types defines a union type. Every member MUST be a distinct service class.
2. A union that has one member after removing `error` and `()` is the type of that member (see 5.3.4/r2).
3. A union that has a type name, as in `type U A|B;`, has that name. An inline union has the names of its members joined by `_`, in the order of declaration, such as `A_B`, and the description `auto-generated union type from Ballerina`.
4. The possible types of the union are its members.
5. A union with `()` is nullable.

#### 6.3.3. Compile-time validation

| Code | Severity | Condition |
|---|---|---|
| `GRAPHQL_110` | Error | A member of a union return type is not a distinct service class. One diagnostic is reported per member. |

#### 6.3.4. Example: Union

`U` is a union with the members `A` and `B` (rules 6.3.2/r1 and 6.3.2/r3), and `uopt` is nullable (rule 6.3.2/r5).

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get u() returns U => new A();
    resource function get uopt() returns U? => ();
}

type U A|B;

distinct service class A {
    resource function get a() returns string => "a";
}

distinct service class B {
    resource function get b() returns string => "b";
}
```

### 6.4. Enums

#### 6.4.1. Description

A Ballerina `enum` defines an enum type.

#### 6.4.2. Behaviour

1. The enum type has the name of the `enum`, and one value per member, named by the name of the member.
2. The enum values of an introspection result are listed in an order that is _unspecified_.
3. An enum literal in a query is the name of a member. A string literal, and a name that is not a member, are rejected.
4. An enum whose members have string values other than their names is _unspecified_.
5. The doc comment and the `@deprecated` annotation of a member are the description and deprecation of the value.

#### 6.4.3. Example: Enum

The values are `NORTH` and `SOUTH`. The query `{ dir(d: NORTH) }` is valid (rule 6.4.2/r3), and `{ dir(d: "NORTH") }` is rejected.

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get dir(Direction d) returns Direction => d;
}

enum Direction {
    NORTH,
    SOUTH
}
```

### 6.5. Input types

#### 6.5.1. Description

The parameters of a resolver, and the fields of the records used as parameter types, are input types.

#### 6.5.2. Behaviour

1. An input type is a scalar, an enum, a record, an array of an input type, or one of those in a union with `()`. An array of arrays is accepted.
2. A record used as an input type defines an input object with the name of the record, and a field per record field, with nullability as in 5.3.4/r1. An optional record field is nullable.
3. A record type used as an input type MUST have at least one field, MUST have a name, and MUST NOT be used as an object type in the service. A record that is an alias is rejected.
4. A union input type MUST have exactly one member other than `()`. A union with `error` is rejected.
5. An input record field with a type that does not satisfy rule 1 is rejected.
6. A parameter or an input record field with a default value is not required, even when its type is non-null. An omitted argument takes the default value. The argument value `null` is accepted only if the type is nullable.
7. The schema shows a default value, for a parameter or an input record field, as follows: a literal in its source text, so that `"x"` is `"x"` and `5` is `5`; a list constructor as `[<members>]`; a mapping constructor as `{<name> : <value>, ...}`; a constant or an enum member as its value or name. A default value of `()` is not shown. Any other expression is shown as `""`.
8. The default value that is a string constant is shown as a string literal, with quotation marks.
9. A field of an input record that is deprecated gets a warning, and its deprecation is not part of the schema.
10. The description of an input object field is as specified in 5.3.6/r4.

#### 6.5.3. Compile-time validation

| Code | Severity | Condition |
|---|---|---|
| `GRAPHQL_103` | Error | A parameter has an unsupported type, such as `json`, `map`, `byte[]`, `any`, `anydata`, `error`, `table`, or a class, or an `error` member in a union. |
| `GRAPHQL_115` | Error | A record type used as an input type is used as an object type in the service. |
| `GRAPHQL_121` | Error | A union input type has no member other than `error` and `()`. |
| `GRAPHQL_122` | Error | A union input type has more than one member other than `()`. |
| `GRAPHQL_131` | Error | An anonymous record type is a parameter type. |
| `GRAPHQL_147` | Error | A record used as an input type has no fields. |
| `GRAPHQL_201` | Warning | A field of an input record is annotated `@deprecated`. |
| `GRAPHQL_205` | Warning | The default value of a parameter or input field cannot be inferred at compile time. |
| `GRAPHQL_206` | Warning | A mapping constructor in a default value has a member that is not a key-value pair. |
| `GRAPHQL_207` | Warning | A default value is neither a literal nor a list, mapping or constant expression. |
| `GRAPHQL_208` | Warning | A list constructor in a default value has a spread member. |
| `WARNING_209` | Warning | A default value of a field of an input record cannot be validated because the included record is defined in another module. |
| `WARNING_210` | Warning | The default values of an input record cannot be validated because the record is defined in another module. |

#### 6.5.4. Example: Input object with defaults

The argument `f` has type `Filter!`, and `{ inp }` is valid because `f` has a default (rule 6.5.2/r6). The default of `Filter.dir` is shown as `NORTH` (rule 6.5.2/r7).

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get inp(Filter f = {name: "x"}) returns string => f.name;
}

type Filter record {|
    string name;
    string[] tags = [];
    Direction dir = NORTH;
|};

enum Direction {
    NORTH,
    SOUTH
}
```

#### 6.5.5. Example: Invalid input union

The parameter is rejected with `GRAPHQL_103` for the `error` member (rule 6.5.2/r4).

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get greeting(string|error name) returns string => "Hello";
}
```

### 6.6. Interfaces

#### 6.6.1. Description

A distinct service object type that is returned by a field defines a GraphQL interface. A distinct service class that includes it defines an object type that implements the interface.

#### 6.6.2. Behaviour

1. An interface has the fields of the resource methods of the object type. The interface and its implementations MUST be distinct, and the implementations MUST implement every resource method of the interface.
2. An implementing class has the fields of the interface and of its own resource methods, and lists the interface in its `interfaces`.
3. An interface may include other interfaces. An implementing class lists all interfaces it implements, directly or through other interfaces.
4. The `possibleTypes` of an interface are the classes that implement it, directly or through other interfaces.
5. An interface MUST NOT contain `remote` methods, and MUST have at least one resource method.
6. An object type in a field that returns an interface may be any implementing class.

#### 6.6.3. Compile-time validation

| Code | Severity | Condition |
|---|---|---|
| `GRAPHQL_116` | Error | A service object type used as an interface is not `distinct`. |
| `GRAPHQL_123` | Error | A class that implements an interface is not `distinct`. |

#### 6.6.4. Example: Interfaces

`Resource` includes `Node`. `Image` has the fields `id`, `url` and `thumb`, and implements `Node` and `Resource` (rules 6.6.2/r2 and 6.6.2/r3).

```ballerina
import ballerina/graphql;

service on new graphql:Listener(9090) {
    resource function get node() returns Node => new Image();
}

public type Node distinct service object {
    resource function get id() returns string;
};

public type Resource distinct service object {
    *Node;
    resource function get url() returns string;
};

public distinct service class Image {
    *Resource;

    resource function get id() returns string => "1";
    resource function get url() returns string => "u";
    resource function get thumb() returns string => "t";
}
```

#### 6.6.5. Example: Non-distinct interface

The interface `Profile` is not distinct and is rejected with `GRAPHQL_116` (rule 6.6.1).

```ballerina
import ballerina/graphql;

public type Profile service object {
    resource function get name() returns string;
};

public distinct service class Student {
    *Profile;
    resource function get name() returns string => "n";
}

service on new graphql:Listener(9090) {
    resource function get profile() returns Profile => new Student();
}
```

### 6.7. Type identity

1. Types are identified by name in the schema. A name that is the name of two types of a service is _unspecified_.
2. The names `Query`, `Mutation` and `Subscription` denote the root types.

### 6.8. Compile-time validation

The diagnostics of types are in the subsections they apply to: [6.1.2.3](#6123-compile-time-validation), [6.2.3](#623-compile-time-validation), [6.3.3](#633-compile-time-validation), [6.5.3](#653-compile-time-validation) and [6.6.3](#663-compile-time-validation). The other diagnostics of schema generation are in [5.4. Compile-time validation](#54-compile-time-validation).

### 6.9. Errors

The errors of argument and result processing are specified in [9. Errors](#9-errors).

## 7. Request processing

This section specifies how a GraphQL request received over HTTP is read, parsed, validated, executed and answered. The subscription transport (WebSocket) is specified in the subscriptions section; the file upload request format is specified in the file upload section.

### 7.1. Request transport

#### 7.1.1. Description

A GraphQL request is carried in an HTTP `GET` or `POST` request to the base path of the service. The service extracts the document, the operation name and the variable values from the HTTP request, and answers with a JSON response.

#### 7.1.2. Behaviour

1. The service accepts HTTP `GET` and `POST` requests at its base path. A request with any other method is answered with status `405` by the underlying HTTP service.
2. For every `GET` and `POST` request the service first creates the context, then authenticates the request, and then processes the request as specified in this section. A failure in an earlier step ends the request.
3. A `GET` request MUST carry a non-empty `query` query parameter, which holds the document. Otherwise the request is rejected with status `400` and a `text/plain` body.
4. For a `GET` request, the `operationName` query parameter, when present, holds the operation name.
5. For a `GET` request, the handling of the `variables` query parameter is _unspecified_.
6. A `POST` request is dispatched on its `Content-Type` header value:
    1. The value `application/json` selects the JSON body format (rules 7 to 10).
    2. The value `application/graphql` is rejected with status `400` and a `text/plain` body.
    3. A value that contains `multipart/form-data` selects the multipart format, which is specified in the file upload section.
    4. Any other value, including an absent header and `application/json` followed by parameters such as `charset`, is rejected with status `400` and a `text/plain` body.
7. A JSON body MUST be a JSON object whose `query` property is a non-empty string holding the document. Otherwise the request is rejected with status `400` and a `text/plain` body.
8. The `variables` property is optional. An absent or `null` value means that no variable values are provided. A JSON object provides the variable values. Any other JSON type causes the request to be rejected with status `400` and a `text/plain` body.
9. The `operationName` property is used as the operation name when it is a string. A value of any other JSON type, including `null`, is ignored as if the property were absent.
10. Any other property of the JSON body is ignored.
11. A request that passes rules 3 to 10 is processed as specified in [Processing phases](#72-processing-phases). The response body of such a request is a JSON object and its `Content-Type` is `application/json`.

#### 7.1.3. Errors

| Condition                                                        | Status | Response                  |
|------------------------------------------------------------------|--------|---------------------------|
| `GET` without a non-empty `query` parameter (rule 3)             | `400`  | `text/plain` message      |
| `POST` with an unsupported `Content-Type` (rule 6)               | `400`  | `text/plain` message      |
| JSON body that is not an object, or has no valid `query` (rule 7) | `400`  | `text/plain` message      |
| `variables` of an invalid type (rule 8)                          | `400`  | `text/plain` message      |
| HTTP method other than `GET` and `POST` (rule 1)                 | `405`  | produced by the HTTP service |

The text of a `text/plain` message is _implementation-defined_.

#### 7.1.4. Interactions

- The context initializer function and the authentication of the service run before the request is read (rule 2). An error returned by the context initializer function is answered as specified in [Error response format](#91-error-response-format).
- A `POST` request with a `multipart/form-data` content type is processed as specified in the file upload section, after which the `operations` part is processed as a JSON body.
- A subscription operation received over HTTP is not executed as a subscription, see [Operations](#74-operations).

#### 7.1.5. Example: POST request with variables

The following request selects the operation `Greeting` and provides one variable value. It illustrates rules 6.1, 7, 8 and 9.

```http
POST /graphql HTTP/1.1
Content-Type: application/json

{"query": "query Greeting($n: String!) { greet(name: $n) }", "operationName": "Greeting", "variables": {"n": "Ann"}}
```

#### 7.1.6. Example: Rejected request

A `POST` request with the header `Content-Type: application/json; charset=utf-8` is answered with status `400` and a `text/plain` body, as stated in rule 6.4.

### 7.2. Processing phases

#### 7.2.1. Description

The service processes the document of a request in phases: parsing, operation selection, validation, execution and response formatting. The phases before execution decide whether any resolver runs at all.

#### 7.2.2. Behaviour

1. The phases run in this order: parsing ([Document syntax](#73-document-syntax)), operation selection ([Operations](#74-operations)), validation ([Document validation](#75-document-validation)), execution ([Execution](#78-execution)) and response formatting ([Response formatting](#79-response-formatting)).
2. When parsing, operation selection or validation reports an error, the service does not execute the document: no resolver and no interceptor runs. The response has status `400` and its body is a JSON object with an `errors` array and no `data` property.
3. When parsing finds a syntax error, the response holds that error only. Parsing stops at the first syntax error.
4. When operation selection fails, the response holds the selection error only. The errors that parsing collected without stopping, such as duplicate operation names, are not reported.
5. When operation selection succeeds, validation evaluates every rule of [Document validation](#75-document-validation) and the response holds all the errors found, in the following order:
    1. the errors that parsing collected without stopping, in document order;
    2. fragment cycle errors;
    3. unknown fragment errors, then unused fragment errors;
    4. query depth errors;
    5. query complexity errors;
    6. subscription errors;
    7. directive errors;
    8. variable errors;
    9. field, argument and fragment type condition errors;
    10. introspection errors.
6. Within one group of rule 5, the errors are in the order of a depth-first traversal of the document, except that the unused fragment errors of rule 5.3 follow the unknown fragment errors. The position of field conflict errors (see [Execution](#78-execution)) among these groups is _unspecified_.
7. When the document is valid, the service executes the selected operation. The response has status `200`, even when it contains errors (see [Error response format](#91-error-response-format)).
8. The query depth, query complexity, directive, variable, field and introspection rules apply to the selected operation only. The fragment cycle, unknown fragment and unused fragment rules apply to the whole document, including the operations that are not selected.

#### 7.2.3. Interactions

- When document caching is enabled, a document that parsed without any collected error is cached by its standardized text, and a cached document skips the parsing phase. The validation and execution phases always run.
- The query depth, query complexity and introspection rules are configured through the service configuration, see [Validation limits](#18-validation-limits).

#### 7.2.4. Example: Order of validation errors

For a service that has an object type `Person`, a document with an unused fragment, an unused variable and an unknown field produces three errors in the order unused fragment, unused variable, unknown field (rules 5.3, 5.8 and 5.9). The example illustrates rule 5.

```graphql
query ($u: Int) { nope }
fragment F on Person { name }
```

### 7.3. Document syntax

#### 7.3.1. Description

The parser accepts documents that consist of operation definitions and fragment definitions, as in the executable part of the GraphQL grammar.

#### 7.3.2. Behaviour

1. A document is a sequence of operation definitions and fragment definitions. Any other top-level token, such as a type system definition, is a syntax error.
2. The following are ignored between tokens: spaces, tabs, line terminators, commas and comments. A comment starts at `#` and ends at the end of the line. A byte order mark is not ignored and is a syntax error.
3. A name consists of ASCII letters, ASCII digits and `_`, and does not start with a digit. Any other character in a name position is a syntax error. Keywords are case-sensitive.
4. An operation definition is `query`, `mutation` or `subscription`, an optional name, optional variable definitions, optional directives and a selection set. A selection set that starts a document, optionally preceded by variable definitions and directives, is an anonymous query.
5. A variable definition is `$name: Type`, optionally followed by `= value`. A type is a name, a list type written `[Type]`, or either of these followed by `!`. A variable definition has no directives.
6. A selection set is `{` followed by at least one selection and `}`. A selection is a field, a fragment spread (`...Name`) or an inline fragment (`... on Type { ... }`). An inline fragment MUST have a type condition. The `on` keyword is not a valid fragment name.
7. A field is an optional alias followed by `:`, a name, optional arguments, optional directives and an optional selection set. An argument list is `(` followed by at least one argument and `)`.
8. A value is a variable, an Int, a Float, a String, a Boolean, `null`, an enum value (a name), a list or an input object. A variable is not allowed in the default value of a variable definition or in an argument of a directive on a query or mutation operation.
9. An Int literal is a signed 64-bit integer. A literal outside this range is reported as an error with status `400`. A Float literal has digits on both sides of the `.` or an exponent. A literal such as `.5`, `1.` or `+5` is a syntax error.
10. A String is written between `"` on one line, or between `"""` over several lines. In a block string the common leading indentation is removed and the result is trimmed.
11. The interpretation of backslash escape sequences in a String is _unspecified_.
12. A name that appears twice as a field of one input object literal is a syntax error.
13. The first syntax error ends parsing. Its `locations` holds the line and column of the offending token, counted from 1.
14. Parsing records the following errors without stopping, each with the locations of the offending definitions:
    1. a variable name defined twice in one operation;
    2. an anonymous operation in a document that has another operation;
    3. two operations with the same name;
    4. two fragment definitions with the same name.

#### 7.3.3. Errors

| Condition                         | Error                            | Phase    |
|-----------------------------------|----------------------------------|----------|
| Rules 1 to 8, 12 violated         | syntax error, first only         | parsing  |
| Int literal out of range (rule 9) | error with the literal's location | parsing |
| Rule 14 conditions                | one error per condition          | parsing  |

All of them are returned as specified in [Processing phases](#72-processing-phases). The message text is _implementation-defined_.

#### 7.3.4. Example: Syntax error

The document `{ hello ` is rejected with status `400` and one error whose location is the end of the document. It illustrates rules 6 and 13.

### 7.4. Operations

#### 7.4.1. Description

A document can define several operations. The request selects the one that the service validates and executes.

#### 7.4.2. Behaviour

1. When the request has an operation name, the selected operation is the operation of the document with exactly that name. When there is none, operation selection fails.
2. When the request has no operation name, the document MUST define exactly one operation, which is then selected. A document with no operation, or with more than one operation, fails operation selection.
3. Whether an operation name can select an anonymous operation is _unspecified_.
4. A failed selection is reported as an error with an empty `locations` array.
5. The operation kind MUST be configured in the schema. The `Query` type always exists. The `Mutation` type exists when the service has remote methods, and the `Subscription` type exists when the service has subscribe resources. Otherwise validation reports an error at the operation.
6. A subscription operation received over HTTP is not executed. The request is answered with an error response; its status and payload are _unspecified_. (The release answers `200` with `{"data":null}`, see finding B16.)

#### 7.4.3. Errors

| Condition                        | Error                                   |
|----------------------------------|-----------------------------------------|
| No operation with the given name | operation selection error (rule 1)      |
| Zero or several operations without a name | operation selection error (rule 2) |
| Operation kind not configured    | validation error at the operation (rule 5) |

#### 7.4.4. Example: Selecting an operation

For the document `query A { hello } query B { greet(name: "b") }`, the operation name `B` selects the second operation, the operation name `Z` fails (rule 1) and an absent operation name fails (rule 2).

### 7.5. Document validation

#### 7.5.1. Description

Before execution, the service validates the selected operation, and the fragment definitions of the document, against the schema. Every violated rule is reported in one response.

#### 7.5.2. Behaviour

1. Validation evaluates all the rules in this list and reports every error found. The order of the errors is specified in [Processing phases](#72-processing-phases). The `locations` of an error is given with each rule.
2. Operation kind: the operation kind is configured in the schema (see [Operations](#74-operations)). Location: the operation.
3. Field existence: every field of a selection set is defined by the type of its parent. A selection set under a union type may select `__typename` only, outside of fragments. `__typename` is defined on every composite type; `__schema` and `__type` are defined on the `Query` type only. Location: the field.
4. Selection sets: a field of an object, interface or union type has a selection set, and a field of a scalar or enum type has none. Location: the field.
5. Arguments of a field: every argument is defined by the field. Every argument whose type is non-null and that has no default value is provided. Location: the argument for an unknown argument, the field for a missing argument.
6. A field or a directive that provides the same argument name more than once is _unspecified_.
7. Argument values: a literal value matches the type of the argument.
    1. An `Int` literal is accepted for `Int`, `Float`, `Decimal` and `ID`. A `Float` literal is accepted for `Float` and `Decimal`. A `String` literal is accepted for `String` and `ID`. A `Boolean` literal is accepted for `Boolean`. An `Int` literal for a `Float` argument is converted to a float.
    2. An enum argument takes a name that is a value of the enum. A String literal is not accepted for an enum.
    3. An input object literal defines only fields of the input type, and defines every field whose type is non-null and that has no default value.
    4. A list argument takes a list literal whose elements match the element type. A value that is not a list literal is not accepted for a list argument.
    5. `null` is accepted only for a nullable type.
    Location: the value.
8. Fragment type conditions: the type of a type condition exists, and a fragment can be spread in its parent. A fragment can be spread when its type condition is the parent type, or when the parent type is an interface or union type that has the type condition as a possible type. Location: the type condition for an unknown type, the spread for a fragment that cannot be spread.
9. The selections of a fragment whose type condition is a possible type of an interface or union parent type are validated by the rules of this list: _unspecified_.
10. Fragment definitions: a fragment is not spread within itself directly or through other fragments; every spread refers to a defined fragment; every defined fragment is spread at least once from some operation of the document. Location: the spread for a cycle and for an unknown fragment, the fragment definition for an unused fragment. These rules apply to the whole document.
11. Directives: every directive is defined by the schema, is used at a location that the directive permits, appears at most once at a location, has only arguments that the directive defines, and has every argument that the directive defines with a non-null type and no default value. Location: the directive, the argument for an unknown argument.
12. Variables: see [Variables](#76-variables).
13. Fields with the same response key in one selection set have the same field name and the same arguments, see [Execution](#78-execution).
14. Query depth, query complexity and introspection: see [Validation limits](#18-validation-limits).
15. A subscription operation selects exactly one top-level field, and that field is not `__schema`, `__type` or `__typename`. Location: the second top-level selection for the first condition, the introspection field for the second.

#### 7.5.3. Errors

Each violation is reported as an error object (see [Error response format](#91-error-response-format)) in a response with status `400` and without `data`. The message text is _implementation-defined_.

#### 7.5.4. Interactions

- A selection that a `@skip` or `@include` directive removes is validated as any other selection, see [`@skip` and `@include`](#81-skip-and-include).
- The directive rule of rule 11 applies to the default directives `@skip`, `@include` and `@deprecated` only; a document cannot define directives.

#### 7.5.5. Example: Unknown field and missing argument

For the service with the resource `greet(string name)`, the document `{ nope greet }` fails with two errors, an unknown field `nope` at line 1 column 3 (rule 3) and a missing argument `name` of `greet` (rule 5), in document order.

### 7.6. Variables

#### 7.6.1. Description

An operation defines variables that its fields and directives use as values. The request supplies the values of the variables as a JSON object.

#### 7.6.2. Behaviour

1. A variable is defined once per operation, as `$name: Type`, optionally with a default value, see rule 14 of [Document syntax](#73-document-syntax).
2. The type of a variable definition exists in the schema. Whether it is required to be an input type is _unspecified_.
3. A property of the `variables` object that no variable of the selected operation defines is ignored.
4. A provided value is checked against the type of the variable:
    1. `String`: a JSON string.
    2. `Int`: a JSON integer. A JSON string, or a number with a fractional part, is rejected.
    3. `Float` and `Decimal`: a JSON number. An integer is converted to the type.
    4. `Boolean`: a JSON boolean.
    5. `ID`: a JSON string or a JSON integer.
    6. An enum type: a JSON string that is a value of the enum.
    7. An input object type: a JSON object that has only fields of the type and has every non-null field without a default value. The fields are checked by the same rules.
    8. A list type: a JSON array whose elements are checked against the element type. A value that is not an array is rejected.
    9. A non-null type does not accept `null`.
5. A variable that the request does not provide takes its default value when the definition has one, and the default value is checked against the type of the variable (an `Int` default is accepted for `Float`). A variable without a default value, and without a provided value, is an error when its type is non-null.
6. A nullable variable that has neither a provided value nor a default value is `null` where it is used, and `null` is rejected where the argument type is non-null.
7. A variable is used somewhere in the selected operation, including in its fragments and in the arguments of its directives. A variable that is defined and not used, and a variable that is used and not defined, are errors.
8. The type of a variable is compatible with the position where it is used. In a position whose type is non-null, the variable has a non-null type, or has a nullable type and a default value (its own, or the argument's). A list type is used in a list position only, and the element types are compatible. Two named types are compatible only when they are the same type.
9. A variable can be used in the arguments of fields and of directives on fields and fragments, as a value, as an element of a list and as the value of a field of an input object. A variable cannot be used in a default value.
10. The errors of this section are reported with the location of the variable definition (unused variable, unknown type) or of the variable usage (the other errors).

#### 7.6.3. Errors

| Condition                                  | Error                                |
|--------------------------------------------|--------------------------------------|
| Variable defined twice                     | parsing error (rule 1)               |
| Unknown type (rule 2)                      | validation error                     |
| Value of the wrong type (rule 4)           | validation error                     |
| Required variable not provided (rule 5)    | validation error                     |
| Unused or undefined variable (rule 7)      | validation error                     |
| Incompatible usage (rule 8)                | validation error                     |

All of them have status `400`; see [Processing phases](#72-processing-phases).

#### 7.6.4. Example: Variable defaults and nulls

For `query ($n: String = "x") { greet(name: $n) }`, the request without `variables` executes `greet(name: "x")` (rule 5). The same operation with `{"n": null}` fails, because `greet` has a non-null parameter (rule 6). The operation `query ($n: String) { greet(name: $n) }` fails the usage check, because a nullable variable without a default value is used where `String!` is expected (rule 8).

### 7.7. Fragments

#### 7.7.1. Description

A named fragment definition is a reusable selection set on a type, applied with a fragment spread. An inline fragment applies a selection set conditionally in place.

#### 7.7.2. Behaviour

1. A fragment spread applies the selections of the definition of the named fragment at the place of the spread.
2. A fragment applies to a value when the type condition is the runtime type of the value, or when it is an interface that the runtime type implements. For other values the fragment contributes no field.
3. Fragments can be nested. The rules for cycles, unknown fragments and unused fragments are in [Document validation](#75-document-validation).
4. The name of a fragment is unique in the document; a second definition with the same name is an error, see [Document syntax](#73-document-syntax).
5. Variables used in a fragment count as used for the operation that spreads the fragment.
6. A fragment spread, and an inline fragment, can carry `@skip` and `@include`; a fragment definition cannot.
7. Fragment fields are counted by the query depth and query complexity rules at every spread.

#### 7.7.3. Errors

Fragment errors are validation errors, see [Document validation](#75-document-validation).

#### 7.7.4. Example: Fragments on an interface

For an interface `Animal` and the object `Dog` that implements it, the selection `animal { n ... on Dog { bark } }` returns `bark` only when the runtime value is a `Dog` (rule 2).

### 7.8. Execution

#### 7.8.1. Description

Execution resolves the fields of the selected operation, in the order and concurrency described below, and builds the `data` of the response.

#### 7.8.2. Behaviour

1. Before execution, selections that `@skip` or `@include` remove are dropped, see [`@skip` and `@include`](#81-skip-and-include).
2. Fields of the same selection set that have the same response key (the alias, or else the field name) are merged. Two such fields are merged when they have the same field name and equal arguments: their selection sets are combined. Otherwise the document is invalid, because the fields conflict.
3. A conflict of rule 2 is a validation error. Its `locations` hold the locations of all the conflicting fields.
4. Fragments of a selection set that have the same type condition are merged in the same manner.
5. The top-level fields of a mutation operation are executed one after another, in document order. An error of one field does not prevent the execution of the next ones.
6. The top-level fields of a query operation are executed concurrently when the service object is isolated, and one after another in document order otherwise. The selected fields of an object value are executed in the same manner according to whether the object value is isolated. An object is isolated when it is declared `isolated` or the compiler infers it so.
7. A field is resolved by calling the matching resource method (`get` accessor) or remote method of the service object, with the arguments of the field. `__typename`, `__schema` and `__type` are resolved by the library.
8. The value of a field of a record type or of a service object type is an object that holds the selected fields, in the manner of rule 12. A selected field that a record value does not contain is `null`. The mapping of the other return types to the schema is specified in the type system section.
9. The constraint checks of [Constraint validation](#184-constraint-validation) and the conversion of `ID` arguments run after argument coercion and before the method is called. When one of them fails, the method is not called, the field is `null` and an error is added to the response.
10. When a method returns an `error`, the field is `null` and an error is added to the response, see [Service error handling](#92-service-error-handling). An error does not stop the other fields.
11. When a method panics, the program terminates; the panic is not converted to a GraphQL error.
12. The fields of a response object are in the order of the selection set. The order of the execution does not change it.

#### 7.8.3. Errors

| Condition                                  | Result                                                          |
|--------------------------------------------|-----------------------------------------------------------------|
| Conflicting fields (rule 3)                | validation error, status `400`                                  |
| Method returns an `error` (rule 10)        | error in `errors`, status `200`                                 |
| Constraint or `ID` conversion failure (rule 9) | error in `errors`, status `200`                             |
| Method panics (rule 11)                    | the program terminates                                          |

#### 7.8.4. Interactions

- Interceptors, field caching, DataLoader and the context are specified in their own sections; they apply while a field is resolved.
- `@skip` and `@include` are evaluated before execution (rule 1).

#### 7.8.5. Example: Merging fields

`{ person { name } person { age } }` returns one `person` object with `name` and `age` (rule 2). `{ hello(name: "a") hello(name: "b") }` is invalid, because the two `hello` fields have different arguments (rule 3).

### 7.9. Response formatting

#### 7.9.1. Description

The service builds the JSON response from the executed fields and the errors that were collected.

#### 7.9.2. Behaviour

1. The response is a JSON object. A response of an executed operation has a `data` property, and has an `errors` property when at least one error occurred. A response of a document that was not executed has an `errors` property and no `data` property.
2. `data` is a JSON object with one property per response key of the selection set, or `null` as specified in rule 4. When every selection of the operation was removed, `data` is `{}`.
3. A field that returned an error, or `null`, is `null` in `data`.
4. A field whose type is non-null (including non-null elements of a list) never appears as `null`. When such a field would be `null`, its parent object becomes `null` instead; this is repeated until a nullable position is reached. When the top-level object becomes `null`, `data` is `null`.
5. The `errors` array of an executed operation is sorted in ascending order by the line of the last location of each error. An error without `locations` sorts first. The order of errors that have the same line is _unspecified_.
6. The `errors` property is absent when there are no errors.
7. The status of the response is `400` when the document was not executed and `200` otherwise.

#### 7.9.3. Interactions

- The error object is specified in [Error response format](#91-error-response-format).
- The `data` of a field that carries an `error` and a nullable type is `null`, and the rest of `data` is kept (see the example of [Service error handling](#92-service-error-handling)).

#### 7.9.4. Example: Null propagation

For a service whose `Prof` object has the non-null field `age` that returns an error, the document `{ prof { name age } }` returns `age` as `null`, which makes `prof` and then `data` `null`, and one error with the path `["prof", "age"]` (rule 4).

## 8. Directives

### 8.1. `@skip` and `@include`

#### 8.1.1. Description

The directives `@skip` and `@include` remove a field, a fragment spread or an inline fragment from the execution of a document, depending on a Boolean condition.

#### 8.1.2. Behaviour

1. `@skip(if: Boolean!)` and `@include(if: Boolean!)` are defined for the locations `FIELD`, `FRAGMENT_SPREAD` and `INLINE_FRAGMENT`.
2. The argument `if` is required. It is a Boolean literal, or a variable that is compatible with `Boolean!`, see [Variables](#76-variables).
3. A selection is executed when no `@skip` on it has `if: true` and no `@include` on it has `if: false`. Neither directive has precedence over the other.
4. A removed selection is not executed: no method is called, and it does not appear in `data`. When it is a fragment spread or an inline fragment, all its selections are removed.
5. The directives are evaluated after validation and before execution, with the values of the variables. A removed selection is validated as any other selection, and it is counted by the query depth and query complexity rules.
6. When all the selections of a selection set are removed, the object is `{}`, and `data` is `{}` when all the selections of the operation are removed.
7. A directive is used at most once at a location.
8. `@skip` and `@include` on an operation or on a fragment definition are errors.

#### 8.1.3. Errors

| Condition                                   | Error                       |
|---------------------------------------------|-----------------------------|
| `if` missing or unknown argument name       | validation error (rule 2)   |
| `if` not Boolean                            | validation error (rule 2)   |
| Directive used twice at a location (rule 7) | validation error            |
| Directive at an invalid location (rule 8)   | validation error            |

All of them have status `400`.

#### 8.1.4. Example: Conditional fields

For `query ($s: Boolean!) { hello @skip(if: $s) a1 }` with `{"s": true}`, `data` is `{"a1": "a1"}`. With `{"s": false}`, `data` holds both fields. `{ hello @skip(if: false) @include(if: false) a1 }` omits `hello`, because the `@include` condition is false (rule 3).

### 8.2. `@deprecated`

#### 8.2.1. Description

The `@deprecated` directive marks the fields and the enum values that are annotated as deprecated in the schema. It is visible through introspection and it does not change execution.

#### 8.2.2. Behaviour

1. The schema defines the directive `@deprecated(reason: String)` for the locations `FIELD_DEFINITION` and `ENUM_VALUE`.
2. A resource method, a remote method, a record field of an object type or an enum member that has the Ballerina `@deprecated` annotation is deprecated in the schema; other fields and enum values are not.
3. The reason of a deprecated item is the text that follows the `# # Deprecated` line of its documentation comment, and is `null` when there is none.
4. Introspection reports `isDeprecated` and `deprecationReason` for a field and an enum value. The `fields` and `enumValues` results omit the deprecated items, unless the argument `includeDeprecated` is `true`. The value of `includeDeprecated` is a Boolean literal or a variable. Its value `null` is _unspecified_.
5. A deprecated field can still be queried and returns its value.
6. The annotation on a field of an input object type is not reflected in the schema.
7. The directive cannot be used in a document: it is reported as a validation error at the directive.

#### 8.2.3. Compile-time validation

The diagnostic `GRAPHQL_201` for a deprecated field of an input record is specified in [6.5.3. Compile-time validation](#653-compile-time-validation).

#### 8.2.4. Errors

Using the directive in a document at a location that it does not permit is a validation error (rule 7), with status `400`.

#### 8.2.5. Example: Deprecated field

```ballerina
service on new graphql:Listener(9090) {
    # Greets.
    # # Deprecated
    # Use greet.
    @deprecated
    resource function get hello() returns string => "hello";
}
```

The introspection of `Query` with `fields(includeDeprecated: true)` reports `hello` with `isDeprecated: true` and `deprecationReason: "Use greet."`, while `fields` without the argument omits it (rules 2 to 4).

## 9. Errors

### 9.1. Error response format

#### 9.1.1. Description

Errors are reported in the `errors` array of the response, as objects with a message and optional location, path and extensions.

#### 9.1.2. Configuration

The error object is the record `graphql:ErrorDetail`. The location is the record `graphql:Location`.

| Field        | Type                 | Default  | Meaning                                                                                                   |
|--------------|----------------------|----------|-----------------------------------------------------------------------------------------------------------|
| `message`    | `string`             | Required | The description of the error.                                                                             |
| `locations`  | `Location[]`         | absent   | The places of the document that the error relates to. An empty array means no place is available.        |
| `path`       | `(int\|string)[]`    | absent   | The response path of the field that the error relates to. Present for the errors of executed fields.      |
| `extensions` | `map<anydata>`       | absent   | Additional information about the error.                                                                   |

| `Location` field | Type  | Default  | Meaning                                  |
|------------------|-------|----------|------------------------------------------|
| `line`           | `int` | Required | The line of the document, counted from 1.   |
| `column`         | `int` | Required | The column of the line, counted from 1.     |

#### 9.1.3. Behaviour

1. Every error in the response is an object with `message`. The other fields are present only when they have a value.
2. The `locations` of an error from an executed field has one entry, the location of the field. The `locations` of a validation error follows [Document validation](#75-document-validation).
3. The `path` of an error from an executed field lists the response keys (aliases, or names when there is no alias) of the field and of its ancestors from the root, and the index of an element for an error in a list.
4. The `extensions` of an error is present only when the error carries extensions, see [Service error handling](#92-service-error-handling).
5. The status of the response is `200` when the document was executed, including when `errors` is non-empty, and `400` otherwise. The errors that are reported at execution are those of fields (methods that return an error, constraint and `ID` conversion failures) and those added with `__addError`.
6. When the context initializer function returns an error, the response is `{"errors": [error]}` with the message of the error and its `extensions` when its detail is a `graphql:ErrorDetail`. The status is `400` for a `graphql:AuthnError` or a `graphql:AuthzError` and `500` for any other error.
7. The ordering of errors is specified in [Response formatting](#79-response-formatting) and [Processing phases](#72-processing-phases).

#### 9.1.4. Errors

The sources of the errors are listed with their statuses in the section of each phase. The messages are _implementation-defined_, with the exception of the messages of errors that a method returns, which are the messages of the returned errors.

#### 9.1.5. Interactions

- The same record describes the errors that the client receives, see the client section.

#### 9.1.6. Example: Error with location and path

For `{ greeting(name: "") }` and a method that returns `error("Invalid name provided")`, the response is `200` with the body below. It illustrates rules 1 to 3 and 5.

```json
{
    "errors": [
        {
            "message": "Invalid name provided",
            "locations": [{"line": 1, "column": 3}],
            "path": ["greeting"]
        }
    ],
    "data": null
}
```

### 9.2. Service error handling

#### 9.2.1. Description

A resource method or a remote method reports an error to the client by returning an `error`. The error is converted to an error object of the response.

#### 9.2.2. Behaviour

1. When a method returns an `error`, the field is `null`, and an error object is added to the response with the message of the error, the location of the field and the path of the field.
2. The execution of the other fields continues, see [Execution](#78-execution). When the type of the field is non-null, which is the case when the return type of the method has no `()` member, `null` propagates as specified in [Response formatting](#79-response-formatting).
3. An element of a list that is an `error` gives `null` for the element and one error object with the index of the element in its path. When the element type is non-null, the whole list field becomes `null`.
4. When the detail of the returned error is a `graphql:ErrorDetail` (a record that has a `message` string, and optionally `extensions`), the `extensions` of the detail are added to the error object. The `message`, `locations` and `path` of the detail are not used. The detail of any other error is not used, even when it has an `extensions` field.
5. The type `graphql:ServiceError` is an error type whose detail is a `graphql:ErrorDetail`.
6. An error that is added without `extensions` is logged at the `ERROR` level, with its stack trace. An error that is added with `extensions` is logged at the `DEBUG` level without a stack trace.
7. A panic in a method is not an error of the response, see [Execution](#78-execution).
8. The same conversion applies to an error that an interceptor returns.

#### 9.2.3. Errors

| Type                  | Meaning                                                              |
|-----------------------|----------------------------------------------------------------------|
| `graphql:ServiceError` | An error with `extensions`, returned by a method (rule 5).          |
| any `error`           | An error without `extensions` (rule 4).                              |

#### 9.2.4. Interactions

- The interceptors are specified in the interceptors section; the `Context` function `__addError` is specified in [The `__addError` function](#93-the-__adderror-function).

#### 9.2.5. Example: Error with extensions

```ballerina
resource function get book(int id) returns Book|graphql:ServiceError {
    return error graphql:ServiceError("Book not found", message = "Book not found",
            extensions = {code: "NOT_FOUND"});
}
```

For `{ book(id: 7) { title } }` the response holds one error with `"extensions": {"code": "NOT_FOUND"}`, a location and the path `["book"]` (rules 1 and 4).

#### 9.2.6. Example: Nullable and non-null fields

For a field `age` of the return type `int|error?` that returns an error, `age` is `null` and the parent object stays in `data` (rule 2). For the return type `int|error` the null propagates to the parent object (rule 2).

### 9.3. The `__addError` function

#### 9.3.1. Description

The function `graphql:__addError` adds an error object to the response of the request without changing the value of any field.

#### 9.3.2. Behaviour

1. The function takes the `Context` of the request and a `graphql:ErrorDetail`, and adds a copy of the detail to the errors of the request.
2. The error object in the response has exactly the fields of the detail: no `locations`, `path` or `extensions` is added when the detail has none.
3. The function does not change the value of the field that is being resolved and does not stop the method. The response can hold `data` with a value and the added error.
4. The added errors are sorted with all the other errors, see [Response formatting](#79-response-formatting).
5. The function does not log.
6. The errors that are added to a context that is not the context of a request in progress are not sent: _unspecified_.

#### 9.3.3. Interactions

- It can be called from a method or an interceptor that has the context.

#### 9.3.4. Example: Adding an error

```ballerina
resource function get greeting(graphql:Context ctx, graphql:Field 'field) returns string? {
    graphql:__addError(ctx, {message: "added", locations: ['field.getLocation()],
            path: 'field.getPath()});
    return "ok";
}
```

The response has `"data": {"greeting": "ok"}` and one error with the message `added` (rules 1 to 3).

## 10. Context

### 10.1. Description

The `graphql:Context` object carries per-request state between the resolvers and interceptors of one operation. It stores key-value attributes, registers DataLoaders, invalidates server-side cache entries, and continues the execution of a field through the interceptor chain.

### 10.2. Configuration

| Field         | Type          | Default                                      | Meaning                                                                                                                                                                                                                       |
|---------------|---------------|----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `contextInit` | `ContextInit` | a function that returns a new empty `Context` | Field of `graphql:ServiceConfig`. The function is called with the `http:RequestContext` and the `http:Request` of the incoming request to create the `Context` for that request. See [Service](#4-service) for the annotation. |

### 10.3. Behaviour

1. The service calls `contextInit` once for every HTTP request, before authentication and before the document is parsed. For a WebSocket connection it calls `contextInit` once, with the upgrade request, when the connection is established (see [Subscriptions](#13-subscriptions)). The `Context` it returns is the `Context` of every resolver and interceptor of that request, or of every subscription of that connection.
2. A `Context` created by `contextInit` is not shared between requests or between connections.
3. `set` stores a value under a string key. If the key already exists, the value is replaced. The empty string is a valid key.
4. A value that is a `value:Cloneable` is stored as a clone, so later changes to the original value are not visible through the `Context`. An `isolated object` is stored by reference.
5. The behaviour of `set` with the value `()` is _unspecified_.
6. `get` returns the value stored under the key. A `value:Cloneable` is returned as a clone, and an `isolated object` is returned as the stored object.
7. `get` returns a `graphql:Error` if the key is not present. The message of the error is _implementation-defined_.
8. `remove` removes the attribute stored under the key and returns its value. It returns a `graphql:Error` if the key is not present, and a later `get` for the same key returns a `graphql:Error`.
9. `registerDataLoader` stores a DataLoader under a key, replacing the DataLoader previously registered under that key. `getDataLoader` returns the DataLoader registered under the key and panics if none is registered. DataLoader behaviour is specified in [DataLoader](#16-dataloader).
10. `invalidate` removes every server-side cache entry whose key starts with the given path followed by a period, where the path consists of field names, not aliases, joined with periods. It returns `()` when no entry matches and when caching is not enabled. It returns the error of the underlying cache when an entry cannot be removed. Cache keys are specified in [Caching](#17-caching).
11. `invalidateAll` removes every server-side cache entry. It returns `()` when caching is not enabled, and the error of the underlying cache when the entries cannot be removed.
12. `resolve` takes a [`graphql:Field`](#11-field-object) and returns the value that results from continuing the execution of that field, as specified in [Interceptors](#12-interceptors): the next interceptor of the field, or, when there is none, the resolver.
13. When the resolver or an interceptor fails with an error, `resolve` returns a `graphql:ErrorDetail` value that describes the error instead of an `error`.
14. The attributes of a `Context` can be read and written by resolvers that run concurrently. Query fields are resolved concurrently when the service object is `isolated`, and sequentially in document order otherwise. Mutation fields are always resolved sequentially in document order. An attribute written by one field is therefore visible to a sibling field of a query only if the order of execution makes it so, which is _unspecified_.
15. For a subscription, one `Context` serves every subscription operation of the connection, and keeps its attributes between the events of a subscription. After each event the errors that the `Context` collected for that event are discarded.
16. A resolver, a remote method or an interceptor's `execute` method receives the `Context` when it declares a parameter of type `graphql:Context`, at any position and with any name. The parameter is not an argument of the GraphQL field, and it does not appear in the schema.

### 10.4. Errors

| Condition                                              | Outcome                                                                                              |
|--------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| `get` or `remove` with a key that is not present       | Returns a `graphql:Error`.                                                                           |
| `getDataLoader` with a key that is not registered      | Panics. The panic is not converted to a GraphQL error.                                               |
| `invalidate` or `invalidateAll` fails in the cache     | Returns the `error` of the cache to the caller.                                                      |
| `contextInit` returns a `graphql:AuthnError` or a `graphql:AuthzError` | HTTP: the request is answered with status `400`. WebSocket: the upgrade is rejected with status `400`. |
| `contextInit` returns any other `error`                | HTTP: the request is answered with status `500`. WebSocket: the upgrade is rejected with status `400`. |

For an HTTP request the body of the response of a failed `contextInit` is a JSON object with an `errors` array that holds one entry with the `message` of the error, and the `extensions` of the error when its detail is a `graphql:ErrorDetail` with `extensions`. For a WebSocket upgrade the body carries no extensions.

### 10.5. Interactions

- `contextInit` runs before the authentication of the service, so a `contextInit` error is returned before an authentication failure is evaluated. See [Authentication and TLS](#22-authentication-and-tls).
- The `Context` that a resolver receives is the same object that the interceptors of that field receive. See [Interceptors](#12-interceptors).
- Cache invalidation applies to the cache of the service. See [Caching](#17-caching).

### 10.6. Example: Attributes

Rules illustrated: 3, 4, 7, 8.

```ballerina
isolated function attributes(graphql:Context context) returns string[]|error {
    context.set("k", "v1");
    context.set("k", "v2");
    string[] result = [];
    result.push((check context.get("k")).toString());   // "v2": the value was replaced
    _ = check context.remove("k");
    value:Cloneable|isolated object {}|graphql:Error missing = context.get("k");
    result.push(missing is graphql:Error ? "missing" : "present");   // "missing"
    return result;
}
```

## 11. Field object

### 11.1. Description

The `graphql:Field` object describes the field of the GraphQL document that is being resolved: its name, alias, response path, type, location and the fields selected under it.

### 11.2. Behaviour

1. A resolver, a remote method or an interceptor's `execute` method receives the `Field` when it declares a parameter of type `graphql:Field`, at any position and with any name. The parameter is not an argument of the GraphQL field, and it does not appear in the schema.
2. The `Field` describes one selection of the document, so two selections of the same schema field with different aliases are resolved with two `Field` objects.
3. `getName` returns the name of the field as declared in the schema, and `getAlias` returns the alias of the selection, or the name when the selection has no alias.
4. `getPath` returns the path of the field in the response: the aliases of the fields from the root of the operation to this field, with the zero-based index of each list element that the path passes through.
5. `getType` returns the schema type of the field, including its wrapping types. A field declared as non-null has the kind `NON_NULL`, whose `name` is `()` and whose `ofType` is the wrapped type; a list has the kind `LIST` in the same way.
6. `getLocation` returns the line and the column, both starting at 1, of the field in the document.
7. `getSubfieldNames` returns the names of the fields selected directly under the field, and `getSubfields` returns one `Field` for each of them, in the same order. Fields that are selected through named fragments and inline fragments are included as if they were written in place.
8. Selections with the same alias are merged: the merged field appears once, at the position of its first occurrence, with the selections of all occurrences combined. Selections with different aliases are separate entries, so `getSubfieldNames` returns the same name twice when the field is selected under two aliases.
9. A field is not included when its selection is removed by `@skip` or `@include`.
10. A field is included only when the schema type of the field, or one of the possible types of that type, declares a field with that name. The introspection field `__typename` is therefore not included.
11. For a field of an interface or union type, the subfields that are selected for any possible type are included, whatever the runtime type of the value is.
12. The order of the entries when fragments on different type conditions are combined with fields is _unspecified_.
13. When no subfield is selected, for example for a field of a scalar or enum type, `getSubfieldNames` returns an empty array and `getSubfields` returns `()`.
14. Each `Field` that `getSubfields` returns reports its own name, alias, type (the type that the declaring type gives the field), location (the first occurrence) and subfields. Its path consists of the path of this field, in which every list index is replaced by the string `"@"`, followed by `"@"` for each list wrapper of the type of this field, followed by the name of the subfield.
15. The `Field` of a field that is resolved inside a list reports the index of its list element in `getPath`. The `Field` of the list field itself reports its own path without an index.

### 11.3. Interactions

- The `Field` is the argument of `Context.resolve` and of the `execute` method of an interceptor. See [Context](#10-context) and [Interceptors](#12-interceptors).
- The `Field` of a subscription is created when the subscription starts and describes the root field of the subscription operation, not an event. See [Subscriptions](#13-subscriptions).
- Directives are applied before the subfields are computed. See [Directives](#8-directives).

### 11.4. Example: Subfields with fragments and aliases

Rules illustrated: 7, 8, 13.

For the field `nested` of the service

```ballerina
service /f on new graphql:Listener(9090) {
    resource function get nested(graphql:Field 'field) returns Nested { ... }
}
```

where `Nested` declares the string fields `desc` and `other`, the document `{ nested { ...F ... on Nested { other } desc } } fragment F on Nested { desc other }` gives `getSubfieldNames()` equal to `["desc", "other"]`, because the selections of `desc` and of `other` are merged. The document `{ nested { a: desc b: desc other } }` gives `["desc", "desc", "other"]`, and `getSubfields()` returns three `Field` objects with the aliases `a`, `b` and `other`. For the field `desc`, `getSubfieldNames()` returns `[]` and `getSubfields()` returns `()`.

## 12. Interceptors

### 12.1. Description

An interceptor runs code before and after a field is resolved. Interceptors are configured for the whole service or for a single field, and they form a chain around the resolver.

### 12.2. Configuration

| Field                                          | Type                                                              | Default | Meaning                                                                                                                                                                                                                                    |
|------------------------------------------------|-------------------------------------------------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `interceptors` of `graphql:ServiceConfig`      | one `readonly & Interceptor`, or an array of `readonly & Interceptor` | `[]`    | The service interceptors. A single interceptor is the same as an array of that interceptor. An empty array configures no interceptor.                                                                                                     |
| `interceptors` of `graphql:ResourceConfig`     | one `readonly & Interceptor`, or an array of `readonly & Interceptor` | `[]`    | The field interceptors of the resource method or remote method that the annotation is attached to.                                                                                                                                         |
| `global` of `graphql:InterceptorConfig`        | `boolean`                                                         | `true`  | Annotation of the interceptor class. `true` applies a service interceptor to every field of the service. `false` applies it only to the top-level fields. The value has no effect on an interceptor that is configured as a field interceptor. |

### 12.3. Behaviour

1. An interceptor is an object of a `readonly` service class that includes `graphql:Interceptor`. The interceptor has a remote method `execute` with a `graphql:Context` and a `graphql:Field` parameter, which returns `anydata|error`. The same interceptor object is used for every request, so `execute` can run concurrently.
2. The chain of a field consists of the service interceptors that apply to the field, in the order of the array, followed by the field interceptors of the field, in the order of the array, followed by the resolver. `Context.resolve` called from `execute` runs the next element of the chain. The code of `execute` that follows the call runs after that element returns, so that the elements complete in the reverse order.
3. A service interceptor applies to every field of the operation at every depth, including the fields of object types and every segment of a hierarchical resource path, unless it is annotated with `global: false`. A service interceptor annotated with `global: false` applies only to the field that is selected directly under the operation, and, for a hierarchical resource path, only to the first segment of the path.
4. The field interceptors of a resource method apply to the field that the method resolves, wherever the field is selected. Field interceptors are configured on the `get` resource methods and `subscribe` resource methods of the root service and of service classes, and on remote methods.
5. Interceptors apply to query fields, to mutation fields, and to each event of a subscription. They do not apply to the introspection fields `__schema`, `__type` and `__typename`.
6. The resolver of a subscription (the `subscribe` resource method) is called once when the subscription starts and is not wrapped by interceptors. The chain of the root field runs once for each event, with the event as the result of the resolver.
7. An `execute` method that returns without calling `Context.resolve` ends the chain: the interceptors after it and the resolver are not called, and the value that `execute` returns is the value of the field.
8. The value that `execute` returns is validated against the type of the field before it is used. An `error`, or a `graphql:ErrorDetail`, is a failure of the field, handled in the same way as an error that the resolver returns. A value of another type fails the field with an error, as specified in rule 9. A value that matches is used as the value of the field.
9. A value matches the type of the field when it follows these rules: `()` matches a nullable type only; a scalar type matches a value of the same scalar type; an enum type matches a `string`; a list type matches an array or a table; an object type matches a `map<anydata>` or a record; a union or interface type matches when it matches one of its possible types. Otherwise the field fails with an error whose message names the interceptor and the expected type. The message is _implementation-defined_.
10. A failed field behaves as any failed field: when its type is nullable, the field is `null` in the response and an entry is added to `errors`, and when its type is non-null the null propagates to the parent as specified in [Errors](#9-errors).
11. The behaviour of an `execute` method that calls `Context.resolve` more than once for the same field is _unspecified_.
12. A panic in an `execute` method is not converted to a GraphQL error.
13. The chain of a field that has a prefetch method starts when the prefetched value is resolved, not when the prefetch method is called. See [DataLoader](#16-dataloader).

### 12.4. Compile-time validation

| Code          | Condition                                                                                              |
|---------------|--------------------------------------------------------------------------------------------------------|
| `GRAPHQL_128` | A service class that includes `graphql:Interceptor` declares a resource method.                        |
| `GRAPHQL_129` | A service class that includes `graphql:Interceptor` declares a remote method other than `execute`.     |

> **Note:** The Ballerina compiler, not the compiler plugin, rejects an interceptor class without an `execute` method, with an `execute` method of another signature, and an interceptor that is not `readonly` where an interceptor is configured. The plugin reports `GRAPHQL_128` and `GRAPHQL_129` only when the module has no other compilation error.

### 12.5. Errors

| Condition                                          | Outcome                                                                                        |
|----------------------------------------------------|------------------------------------------------------------------------------------------------|
| `execute` returns an `error`                       | The field fails with the message of the error. The error is also logged by the service.        |
| `execute` returns a value that does not match      | The field fails with an error, as specified in rules 8 and 9. The error is also logged.        |
| `execute` panics                                   | Not handled by the library. See rule 12.                                                       |

### 12.6. Interactions

- A service interceptor runs before a field interceptor of the same field.
- The server-side cache of a field is consulted by the innermost element of the chain, so the interceptors of a field run for every request, also when the cached value is returned. See [Caching](#17-caching).
- Interceptors are applied to each event of a subscription, as specified in rule 6 and in [Subscriptions](#13-subscriptions).

### 12.7. Example: Order of execution

Rules illustrated: 2, 3.

```ballerina
@graphql:ServiceConfig {interceptors: [new A(), new B()]}
service /s on new graphql:Listener(9090) {
    @graphql:ResourceConfig {interceptors: [new F1(), new F2()]}
    resource function get hello() returns string { return "hi"; }
}
```

When each of `A`, `B`, `F1` and `F2` logs before and after it calls `context.resolve`, resolving `hello` logs: `A` before, `B` before, `F1` before, `F2` before, the resolver, `F2` after, `F1` after, `B` after, `A` after.

### 12.8. Example: Short circuit

Rules illustrated: 7, 8, 9.

```ballerina
readonly service class Short {
    *graphql:Interceptor;
    isolated remote function execute(graphql:Context context, graphql:Field 'field) returns anydata|error {
        return "short";
    }
}
```

A service configured with `new Short()` returns `"short"` for a field of type `String!`, and the resolver is not called. The same interceptor returns `5` for a field of type `Int!` and this value is used, but returning `5` for a field of type `String!` fails the field with an error, and returning `()` for a field of type `String!` also fails the field.

## 13. Subscriptions

### 13.1. Description

A service that has `subscribe` resource methods serves subscription operations over WebSocket, using the `graphql-transport-ws` subprotocol. The service sends an event for each element of the stream that the resolver returns, and keeps the connection alive with `ping` and `pong` messages.

### 13.2. Configuration

| Field                                  | Type      | Default | Meaning                                                                                                                                                                                                                                                                  |
|----------------------------------------|-----------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `keepAlive.enabled` of `graphql:ServiceConfig`      | `boolean` | `true`  | `true` starts the server-side keep-alive of each connection when the connection is initialised. `false` sends no `ping` message; the service still answers the `ping` messages of the client.                                                                          |
| `keepAlive.pingInterval`               | `decimal` | `15`    | Time in seconds that the keep-alive waits before it sends a `ping` message. The configuration is not validated. The behaviour for a value less than or equal to `0` is _unspecified_.                                                                                   |
| `keepAlive.pongTimeout`                | `decimal` | `15`    | Time in seconds that the keep-alive waits for a `pong` message after a `ping` message. The configuration is not validated. The behaviour for a value less than or equal to `0` is _unspecified_.                                                                       |

The number of consecutive `ping` messages that may stay unanswered before the connection is closed is `3`, and is not configurable.

### 13.3. Connection and handshake

1. When the schema of a service has a `Subscription` root type, attaching the service also attaches a WebSocket service to the same listener, at the same path as the HTTP service. The WebSocket listener is started and stopped together with the HTTP listener.
2. A listener that is created from a port number uses HTTP/1.1 when it hosts a service with subscriptions, whatever `httpVersion` is configured, and logs a warning. When the listener is created from an `http:Listener` whose `httpVersion` is not `"1.0"` or `"1.1"`, attaching a service that has subscriptions returns a `graphql:Error`.
3. An upgrade request without a `Sec-WebSocket-Protocol` header is rejected with status `400`.
4. A request with a `Sec-WebSocket-Protocol` header is upgraded whatever the value of the header is. The `101` response includes `Sec-WebSocket-Protocol: graphql-transport-ws` when the client offered that subprotocol, and no `Sec-WebSocket-Protocol` header otherwise. The connection then uses the `graphql-transport-ws` message format.
5. The service calls `contextInit` with the upgrade request. When `contextInit` fails, the upgrade is rejected as specified in [Context](#10-context).
6. The service reads text frames that carry a JSON object with a `type` field. When it receives a frame that is not a text frame, a text frame that is not a JSON object, a message whose `type` is missing or is not one of `connection_init`, `ping`, `pong`, `subscribe` and `complete`, or a `subscribe` message without an `id` or without a `payload` with a string `query`, it closes the connection with status `1003` and a reason that starts with `Invalid format:`. The rest of the reason is _implementation-defined_.
7. The `connection_init` message of the client may carry a `payload`. The service ignores the payload.

### 13.4. Connection lifecycle

1. On the first `connection_init` message, the service replies with a `connection_ack` message that has no payload, and starts the keep-alive when it is enabled.
2. On a further `connection_init` message the service closes the connection with status `4429` and reason `Too many initialisation requests`.
3. On a `subscribe` message that arrives before a `connection_init` message the service closes the connection with status `4401` and reason `Unauthorized`.
4. The closing of a connection on which the client does not send `connection_init`, and the status and the reason of that closing, are _unspecified_.
5. On a `ping` message of the client, in any state, the service replies with a `pong` message that has no payload. On a `pong` message of the client the service sends no reply.
6. On a `complete` message the service stops the subscription with that `id`, and sends no message. A `complete` message with an `id` that is not registered is ignored.
7. When the connection closes, whatever the cause is, the service stops the keep-alive and stops every subscription of the connection. The stream of a stopped subscription is closed when the service next observes that the subscription was stopped.
8. A close frame from the client is answered with a close frame of status `1000`.

### 13.5. Subscribe

1. A `subscribe` message has an `id` and a `payload` with a `query`, and optionally an `operationName`, `variables` and `extensions`. Variables and the operation name select and parameterise the operation as for HTTP requests. See [Request processing](#7-request-processing).
2. The `id` of a subscription is registered when the `subscribe` message is accepted, and stays registered until a `complete` message with that `id` arrives, the subscription completes, or the connection closes. A `subscribe` message with a registered `id` closes the connection with status `4409` and reason `Subscriber for <id> already exists`.
3. A `query` that is empty after trimming is answered with an `error` message whose `payload` is `{"errors": [{"message": "An empty query is found"}]}`. The connection stays open.
4. A document that fails parsing or validation is answered with an `error` message with the same `id`, whose `payload` is a JSON object with an `errors` array that holds the error details, as in the response of an HTTP request. The connection stays open.
5. A subscription operation selects exactly one root field. A second root field, directly or through a fragment, and the introspection fields `__schema`, `__type` and `__typename` as the root field are validation errors. The messages are _implementation-defined_.
6. The behaviour for a `subscribe` message whose selected operation is a query or a mutation is _unspecified_.
7. The service calls the `subscribe` resource method once, with the arguments of the field, and then reads its stream. For each element the service executes the selection set of the field with the element as the value, applies the interceptors, and sends a `next` message with the `id` of the subscription and the response as `payload`: `{"data": {...}}`, with an `errors` array when a field failed.
8. When the stream ends, the service sends a `complete` message with the `id` of the subscription and releases the `id`.
9. When the `subscribe` resource method returns an `error`, the service sends an `error` message with the `id` of the subscription whose `payload` is a JSON array of error details with the message, the locations and the path. The subscription ends and its `id` is released.
10. When the stream returns an `error` for an element, the service sends a `next` message whose `payload` has `data` set to `null` and an `errors` array that describes the error. The service then continues to read the stream.
11. The events of one subscription are sent in the order of the stream. The events of different subscriptions of one connection are interleaved in an unspecified order.
12. After each event, the service clears the DataLoader caches and the placeholders of the `Context`, and discards its errors.
13. A `graphql:Context` and a `graphql:Field` parameter of the `subscribe` resource method receive the `Context` of the connection and the `Field` of the root field. See [Context](#10-context) and [Field](#11-field-object).
14. A document with a subscription operation that is sent in an HTTP request does not call the `subscribe` resource method. The request is answered with an error response; its status and payload are _unspecified_. See [7.4.2](#742-behaviour) rule 6. (The release answers `200` with a `null` root field, see finding C11.)

### 13.6. Keep-alive

1. When the keep-alive is enabled, it starts when the service processes the first `connection_init` message, and it stops when the connection closes. A connection that has not sent `connection_init` receives no `ping` message.
2. The keep-alive repeats the following steps for the connection. It waits `pingInterval` seconds. If a `pong` message arrived since the previous step began, it resets the count of unanswered pings and starts again. Otherwise it sends a `ping` message that has no payload, and waits at most `pongTimeout` seconds for a `pong` message. A `pong` message ends the wait at once and resets the count; the end of the wait without a `pong` message adds 1 to the count of unanswered pings.
3. When the count of unanswered pings reaches `3`, the service closes the connection with status `4408`, reason `Request timeout` and a closing timeout of 5 seconds.
4. Any `pong` message of the client counts, whether or not a `ping` message of the service is pending. A `ping` message of the client does not count.
5. When the `ping` message cannot be sent because the connection is closing, the keep-alive ends without any other action.
6. Each connection has its own keep-alive.

### 13.7. Compile-time validation

The diagnostics `GRAPHQL_124` and `GRAPHQL_125` for the path and the return type of a `subscribe` resource method are specified in [5.4. Compile-time validation](#54-compile-time-validation).

The element type of the stream is validated as the return type of a field, as specified in [Schema generation](#5-schema-generation). A stream whose element type is only `error` is rejected, and a stream of streams is rejected.

### 13.8. Errors

| Condition                                                    | Outcome                                                                  |
|--------------------------------------------------------------|--------------------------------------------------------------------------|
| Message that does not follow the message format              | Connection closed with status `1003`.                                    |
| `subscribe` before `connection_init`                         | Connection closed with status `4401`, reason `Unauthorized`.             |
| `connection_init` sent twice                                 | Connection closed with status `4429`.                                    |
| `subscribe` with a registered `id`                           | Connection closed with status `4409`.                                    |
| Missing `pong` for 3 consecutive `ping` messages             | Connection closed with status `4408`, reason `Request timeout`.          |
| Empty, unparsable or invalid document                        | `error` message with a `{"errors": [...]}` payload; connection stays open. |
| `subscribe` resource method returns an `error`               | `error` message with an array payload; the subscription ends.            |
| Stream returns an `error` element                            | `next` message with `data` `null` and `errors`; the subscription continues. |
| Failure of `contextInit` during the upgrade                  | Upgrade rejected with status `400`.                                      |

### 13.9. Interactions

- The `Context` of the connection is created once, so attributes set by one subscription are visible to the other subscriptions of the same connection and are not visible on other connections. See [Context](#10-context).
- The interceptors of the service apply to each event. See [Interceptors](#12-interceptors).
- Stopping the listener with `gracefulStop` closes the open WebSocket connections without waiting for the subscriptions to complete, and closes the streams. The result of `immediateStop` on a listener that hosts a service with subscriptions is _unspecified_. See [Listener](#3-listener).
- The GraphQL client uses the same subprotocol. See [Client](#21-client).

### 13.10. Example: Message exchange

Rules illustrated: 13.4/1, 13.5/7, 13.5/8, 13.4/3.

For `resource function subscribe ticks(int n = 3) returns stream<int, error?>` that returns the stream `1`, `2`, ...:

```text
client -> {"type":"connection_init"}
server -> {"type":"connection_ack"}
client -> {"type":"subscribe","id":"1","payload":{"query":"subscription { ticks(n: 2) }"}}
server -> {"type":"next","id":"1","payload":{"data":{"ticks":1}}}
server -> {"type":"next","id":"1","payload":{"data":{"ticks":2}}}
server -> {"type":"complete","id":"1"}
```

A `subscribe` message that is sent before `connection_init` closes the connection with status `4401`.

### 13.11. Example: Keep-alive configuration

Rules illustrated: 13.6/2, 13.6/3.

```ballerina
@graphql:ServiceConfig {keepAlive: {pingInterval: 1, pongTimeout: 1}}
service /s on new graphql:Listener(9090) {
    // ...
}
```

A client that never answers sends no `pong` message, so the service sends a `ping` message after 1, 3 and 5 seconds, and closes the connection with status `4408` after 6 seconds.

## 14. File upload

### 14.1. Description

A mutation can receive uploaded files. The service reads the files from a `multipart/form-data` request, using the field names of the GraphQL multipart request specification, and passes them to the remote method as `graphql:Upload` values.

### 14.2. Behaviour

1. A POST request whose `Content-Type` contains `multipart/form-data` is processed as a multipart request. Other content types are processed as specified in [Request processing](#7-request-processing).
2. The request consists of parts. A part whose `Content-Disposition` name is `operations` is the operations, a part named `map` is the map, and any other part is a file. The order of the parts is not significant.
3. The operations part is a JSON object that has the members of a JSON request, and its `variables` member is a JSON object. Otherwise the request is rejected. A JSON array of operations is rejected.
4. The map part is a non-empty JSON object. Each member names a file part by its key and has a non-empty array of strings, the paths, as its value. A path has the form `variables.<name>` for a variable whose value in the operations is `null`, or `variables.<name>.<index>` for an element of a variable whose value is an array, where the element is `null` and the zero-based `index` is less than the length of the array. A path of another form, for example a path into an input object, is rejected. Otherwise the request is rejected.
5. The request must contain at least one file part. Files that no path of the map refers to are ignored.
6. When the same file is mapped to more than one path, every variable receives the same `Upload` value, so that its `byteStream` is consumed once.
7. When a request is rejected, the response has status `400` and a plain text body that holds a message. The messages are _implementation-defined_.
8. When the request is accepted, each variable that a path refers to receives the `Upload` of the file, as a single value for `variables.<name>` and as an array of the files in index order for `variables.<name>.<index>`, and the operation is executed as the JSON request would be. The response is a normal GraphQL response.
9. The `fileName` of an `Upload` is the filename of the part, or the empty string when the part has none.
10. The `mimeType` of an `Upload` is the media type of the `Content-Type` of the part without parameters. A file part that has no `Content-Type` with a type and a subtype rejects the request.
11. The `encoding` of an `Upload` is the value of the `Content-Encoding` header of the part when it has one, and otherwise the whole value of the `Content-Type` header of the part, including its parameters.
12. The `byteStream` of an `Upload` delivers the content of the file as `byte[]` chunks and can be read once.
13. The type `graphql:Upload` is a scalar named `Upload` in the schema. A remote method receives uploads through a parameter of type `graphql:Upload` or `graphql:Upload[]`. A parameter of type `graphql:Upload?`, `graphql:Upload[]?` or `graphql:Upload?[]` does not receive the uploaded files, and its behaviour is _unspecified_.
14. A `graphql:Upload` parameter is not allowed in a resource method, nor in a field of an input object, nor in a multidimensional array.
15. When an `Upload` variable is supplied in a request that is not multipart, the variable cannot be converted and the field fails with an error.

### 14.3. Compile-time validation

| Code          | Condition                                                                |
|---------------|--------------------------------------------------------------------------|
| `GRAPHQL_119` | A resource method has a parameter of type `graphql:Upload`.              |
| `GRAPHQL_120` | A method has a `graphql:Upload` parameter of a multidimensional array type. |

A `graphql:Upload` field in an input object is reported with `GRAPHQL_103`, as an invalid input parameter type.

### 14.4. Errors

| Condition                                                                                          | Outcome                                          |
|----------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `operations` missing, not JSON, not an object, or without an object `variables`                    | Status `400`, plain text message.                |
| `map` missing, not JSON, not an object, empty, with a value that is not a non-empty array of strings | Status `400`, plain text message.                |
| A key of `map` that names no file part, or a path that does not follow rule 4                      | Status `400`, plain text message.                |
| No file part, or a file part without a media type                                                  | Status `400`, plain text message.                |
| A part that cannot be read                                                                         | Status `400`, plain text message.                |
| An `Upload` variable in a request that is not multipart                                            | Status `200`; the field fails with an error.     |

### 14.5. Interactions

- The multipart request passes through `contextInit` and the authentication of the service as any other request. See [Context](#10-context).
- The size limits of the listener apply to the request. See [Listener](#3-listener).
- File upload is not available in subscriptions.

### 14.6. Example: Single file upload

Rules illustrated: 2, 4, 8, 11.

```shell
curl localhost:9090/graphql \
    -F operations='{"query":"mutation($file: Upload!){ one(file:$file) }","variables":{"file":null}}' \
    -F map='{"0":["variables.file"]}' \
    -F 0=@file1.txt
```

The remote method `one(graphql:Upload file)` receives `fileName` `file1.txt`, `mimeType` `text/plain`, `encoding` `text/plain` and the content of the file.

### 14.7. Example: Rejected path

Rules illustrated: 4, 7.

The map `{"0":["variables.file.0"]}` for a variable `file` whose value is `null` rejects the request with status `400`, because the variable is not an array.

## 15. Federation

### 15.1. Subgraph service

#### 15.1.1. Description

A service annotated with `@subgraph:Subgraph` is a federation 2 subgraph. The annotation adds the subgraph schema additions, the `_service` field and, when the module declares entities, the `_entities` field to the schema of the service. The annotation and the other symbols of this section are provided by the `graphql.subgraph` submodule.

#### 15.1.2. Behaviour

1. A service is a subgraph if and only if `@subgraph:Subgraph` is attached to its service declaration or to its service object constructor. The annotation takes no value.
2. The schema of a subgraph contains, in addition to the types of the service: the field `_service: _Service!` on `Query`; the object type `_Service` with the field `sdl: String!`; the scalars `_Any`, `FieldSet` and `link__Import`; the enum `link__Purpose` with the values `EXECUTION` and `SECURITY`; and the directives `@key` and `@link`. The constant `subgraph:ANY` holds the name `_Any` of the scalar.
3. When at least one entity ([15.2.](#152-entities)) exists, the schema also contains the field `_entities(representations: [_Any!]!): [_Entity]!` on `Query` and the union `_Entity`, whose members are the entity types. When no entity exists, the schema contains neither, and a document that selects `_entities` is rejected by validation as selecting an unknown field.
4. The additions are part of the schema returned by introspection, like the other types and fields of the service.
5. A service that is not annotated with `@subgraph:Subgraph` contains none of the additions, even if the module declares entities.
6. `@subgraph:Subgraph` can be combined with `@graphql:ServiceConfig` on the same service declaration, in any order. The same holds for a service object constructor.
7. The `_service` field is specified in [15.4.](#154-service-sdl) and the `_entities` field in [15.3.](#153-entity-resolution).

#### 15.1.3. Compile-time validation

The following checks apply to every GraphQL service, whether or not it is annotated with `@subgraph:Subgraph`.

| Diagnostic | Condition |
|---|---|
| `GRAPHQL_133` | A remote method is named `_entities` or `_service`. |
| `GRAPHQL_134` | A root resource method has the path `_entities` or `_service`. |
| `GRAPHQL_135` | A field returns a type, or a type reachable from the field, named `_Any`, `FieldSet`, `link__Import`, `link__Purpose` or `_Service`, where the type is an enum, a record, a service class or a service object type. |
| `GRAPHQL_136` | An input parameter has a type, or a type reachable from the parameter, named `_Any`, `FieldSet`, `link__Import`, `link__Purpose` or `_Service`, where the type is an enum or a record. |
| `GRAPHQL_137` | The compiler plugin cannot add the `_entities` resolver to a subgraph service. |
| `GRAPHQL_138` | The compiler plugin cannot add the `_service` resolver to a subgraph service. |

#### 15.1.4. Errors

| Condition | Result |
|---|---|
| A document selects `_entities` on a subgraph without entities | Validation error: the field is unknown. |
| The service defines a field or type with a reserved name | Compile-time error ([15.1.3.](#1513-compile-time-validation)). |

#### 15.1.5. Interactions

- A subgraph is attached to a listener, started, detached and configured like any other service ([section 3](#3-listener), [section 4](#4-service)).
- `_service` and `_entities` are resolved like other Query fields, so the service interceptors run for them and for the fields selected below them ([section 12](#12-interceptors)).

#### 15.1.6. Example: Subgraph service

The service exposes the `hello` field and, because `Product` is an entity, the `_entities` field. It illustrates rules 1 to 3 of [15.1.2.](#1512-behaviour).

```ballerina
import ballerina/graphql;
import ballerina/graphql.subgraph;

@subgraph:Entity {
    key: "id",
    resolveReference: resolveProduct
}
type Product record {
    string id;
    string name;
};

isolated function resolveProduct(subgraph:Representation representation) returns Product|error? {
    return {id: check representation["id"].ensureType(), name: "Widget"};
}

@subgraph:Subgraph
service /products on new graphql:Listener(9090) {
    resource function get hello() returns string => "hello";
}
```

### 15.2. Entities

#### 15.2.1. Description

An entity is an object type that the router can resolve across subgraphs from a representation containing its key. The `@subgraph:Entity` annotation designates a record type or a service class as an entity.

#### 15.2.2. Configuration

The annotation `@subgraph:Entity` attaches to a type definition or a service class and has the value type `subgraph:FederatedEntity`.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `key` | `string\|string[]` | Required | The key fields of the entity. Each string becomes the `fields` argument of one `@key` directive of the entity type. A single string produces one directive, and an array produces one directive per element, in the order given. |
| `resolveReference` | `subgraph:ReferenceResolver?` | `()` | The function that resolves the entity from a representation ([15.3.](#153-entity-resolution)). `()` or an omitted field marks the entity as not resolvable in this subgraph. |

#### 15.2.3. Behaviour

1. A record type definition or a service class that carries `@subgraph:Entity` is an entity of every subgraph service declared in the same module. An annotated type declared in another module is not an entity of the service. The annotation on any other kind of type has no effect.
2. The entity type appears in the schema as an object type with its fields generated like those of any object type, and carries one `@key(fields: "<key>")` directive for each element of `key`.
3. The `key` string is used as the `fields` argument without parsing or checking it against the fields of the type. For example, the key `"id organization { id }"` is emitted as is.
4. If `resolveReference` is the nil literal `()` or is not given, each `@key` directive of the entity carries `resolvable: false`. Otherwise the directives carry no `resolvable` argument.
5. An element of `key` that is not a string literal produces no `@key` directive. A `key` field that is neither a string literal nor an array of string literals produces no directive for the entity.
6. The order of the entity types in the schema, in the `_Entity` union and in the SDL is _unspecified_.

#### 15.2.4. Compile-time validation

| Diagnostic | Condition |
|---|---|
| `GRAPHQL_203` | The annotation value contains a spread field or another field that is not a `name: value` pair. The warning asks for key-value pairs. |
| `GRAPHQL_204` | The value of `key`, or an element of it, is not a string literal. The warning asks for a string literal or an array of string literals. |

#### 15.2.5. Interactions

- An entity is also an ordinary object type: it can be returned by fields of the service.
- An annotated type is an entity only in the services of its own module, so each module with a subgraph service declares its own entities.

#### 15.2.6. Example: Key directives

The entity `Multi` has two key strings and no reference resolver, so each `@key` directive is not resolvable (rules 2 and 4 of [15.2.3.](#1523-behaviour)).

```ballerina
@subgraph:Entity {
    key: ["a", "b"],
    resolveReference: ()
}
type Multi record {
    string a;
    string b;
};
```

The SDL of the type is the following.

```graphql
type Multi @key(fields: "a", resolvable: false) @key(fields: "b", resolvable: false) {
  a: String!
  b: String!
}
```

### 15.3. Entity resolution

#### 15.3.1. Description

The `_entities` field resolves a list of representations into entities by calling the reference resolver of the entity that each representation names.

#### 15.3.2. Behaviour

1. Each element of the `representations` argument MUST be an input object that has a `__typename` field. A `null` element, a non-object element, or an object without `__typename` is rejected by request validation, and the field is not executed.
2. The result list has one element for each representation, in the order of the representations. An empty list of representations gives an empty list.
3. The representations are processed in order. For the representation `r` the engine applies the first matching step:
    1. If `r.__typename` is not the name of an entity of the service, the element is `null` with the error `No entities found for {__typename: '<name>'}`.
    2. If the entity has no reference resolver, the element is `null` with the error `No resolvers defined for '<name>' entity`.
    3. Otherwise the engine calls the reference resolver with `r` as a `subgraph:Representation`. Besides `__typename`, the record holds the other fields of `r` unchanged.
4. If the reference resolver returns an `error`, the element is `null` and the error is reported for the element.
5. If the reference resolver returns `()`, the element is `null` and no error is reported.
6. A value returned by the reference resolver is accepted only if it is a value of the entity type. Otherwise the element is `null` with the error `Incorrect return type specified for the '<name>' entity reference resolver.` For an entity that is a record type, a `map<any>` value that is not itself of that record type is not accepted.
7. A failure of one element does not affect the other elements: every failure adds one error with the path `["_entities", <index>]`, and the elements that succeeded are returned.
8. The selection of `_entities` is resolved on the returned entities like on any object value. A selection can use fragments on the entity types, and `__typename`.
9. A panic raised by a reference resolver is not converted to an error of its element.
10. The behaviour for a representation whose `__typename` is not a string is _unspecified_.
11. The error messages are not contractual: the message texts in rule 3 and rule 6 are _implementation-defined_.

#### 15.3.3. Errors

| Condition | Result |
|---|---|
| Invalid representation (rule 1) | Request validation error. The response has the status `400`, and `data` is absent. |
| Unknown entity, entity without resolver, resolver returned an error, resolver returned a value of another type | An error in `errors` with the path `["_entities", <index>]` and a `null` element. |
| Resolver returned `()` | A `null` element without error. |

Every error that the engine reports for an element is also logged ([section 20.4.](#204-logging)).

#### 15.3.4. Example: Resolving representations

For the entity `Product` of [15.1.6.](#1516-example-subgraph-service), the following document asks for two representations, the second naming an unknown type. It illustrates rules 2, 3 and 7.

```graphql
{
  _entities(representations: [{__typename: "Product", id: "1"}, {__typename: "Nope"}]) {
    ... on Product { id name }
  }
}
```

The response has two elements and one error for the second.

```json
{
  "errors": [{"message": "No entities found for {__typename: 'Nope'}", "locations": [{"line": 2, "column": 3}], "path": ["_entities", 1]}],
  "data": {"_entities": [{"id": "1", "name": "Widget"}, null]}
}
```

### 15.4. Service SDL

#### 15.4.1. Description

The `_service` field returns the schema of the subgraph as SDL, which the router uses to compose the supergraph.

#### 15.4.2. Behaviour

1. The `_service` field returns an object with the non-null string field `sdl`.
2. The SDL describes the schema of the service as the subgraph sees it. It starts with an `extend schema` that carries `@link` with the url `https://specs.apollo.dev/federation/v2.0` and the imports `@key` and `FieldSet`. It contains the definitions of the directives `@key` and `@link`, the object types of the service with the `@key` directives of the entities ([15.2.3.](#1523-behaviour)), the scalars `_Any`, `FieldSet` and `link__Import`, the enum `link__Purpose`, the object type `_Service`, the union `_Entity` when entities exist, and the `Query` type including the fields `_service` and `_entities`.
3. The formatting of the SDL, the order of its definitions and the whitespace are _implementation-defined_.
4. The SDL is generated from the schema derived at compile time. It does not change while the service runs.

#### 15.4.3. Interactions

- Disabling introspection with the `introspection` setting of the service affects only `__schema` and `__type`. The `_service` and `_entities` fields stay available.

## 16. DataLoader

### 16.1. DataLoader

#### 16.1.1. Description

A DataLoader collects keys, loads the data of all collected keys with one call of a batch load function, and keeps the results for later lookups. The `graphql.dataloader` submodule provides the `DataLoader` object type, the `BatchLoadFunction` function type and the implementation `DefaultDataLoader`.

#### 16.1.2. Configuration

`DefaultDataLoader` is created with `new dataloader:DefaultDataLoader(loadFunction)`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `loadFunction` | `dataloader:BatchLoadFunction` | Required | The function that loads the data of a batch of keys. It receives a read-only array of keys and returns an array of results, or an `error`. |

#### 16.1.3. Behaviour

1. `add(key)` collects `key` for the next `dispatch`. A key is collected once: a key that is already collected, or whose result is already stored, is ignored. Keys are compared by value, so structured keys such as `{a: 1}` and `[1, 2]` are supported.
2. `dispatch()` does nothing when no key is collected. Otherwise it calls the load function once with all collected keys, in the order in which they were first added, and then forgets the collected keys.
3. The result at position `i` of the array returned by the load function is the result for the key at position `i`. The results are stored until `clearAll()` is called.
4. If the load function returns an `error`, that error is stored as the result of every key of the batch.
5. If the load function returns an array whose length differs from the number of keys, an error is stored as the result of every key of the batch. The message of the error is _implementation-defined_.
6. A panic raised by the load function is not propagated by `dispatch`. The behaviour afterwards is _unspecified_.
7. `get(key, type)` returns the result stored for `key`, bound to `type`. When `type` is omitted, it is inferred from the context.
8. `get` returns an `error` when no result is stored for the key, which includes a key that was never added and a key that was added but not yet dispatched; when the stored result is an error, in which case that error is returned; and when the stored result cannot be bound to `type`. In none of these cases does `get` panic.
9. Because results are stored, adding a key whose result is stored does not cause a new call of the load function, and `get` returns the same result again, until `clearAll()` is called.
10. `clearAll()` removes the collected keys and all stored results.
11. The methods of one instance can be called concurrently. A call to `dispatch` holds the instance while the load function runs.
12. A custom implementation of the `DataLoader` object type can be registered like `DefaultDataLoader`. The engine uses only its `dispatch` and `clearAll` methods ([16.2.](#162-engaging-dataloaders-with-a-service)).

#### 16.1.4. Errors

| Condition | Error |
|---|---|
| `get` of a key without stored result | `error` returned to the caller. |
| `get` of a key whose stored result is an error | That error, returned to the caller. |
| `get` with a result that does not match `type` | `error` returned to the caller. |
| Load function returned an `error` or a wrong number of results | The error is the stored result of each key of the batch, returned by `get`. |

#### 16.1.5. Example: Collecting and loading keys

The calls illustrate rules 1, 2, 3, 8 and 9 of [16.1.3.](#1613-behaviour). `batchNames` is called once, with `[3, 1, 2]`.

```ballerina
import ballerina/graphql.dataloader;

isolated function batchNames(readonly & anydata[] keys) returns anydata[]|error {
    return keys.'map(key => "name-" + key.toString());
}

function load() returns error? {
    dataloader:DefaultDataLoader loader = new (batchNames);
    string|error before = loader.get(1);
    loader.add(3);
    loader.add(1);
    loader.add(3);
    loader.add(2);
    loader.dispatch();
    string name = check loader.get(1);
    loader.add(1);
    loader.dispatch();
    if before is error && name == "name-1" {
        loader.clearAll();
    }
}
```

The first `get` returns an error because nothing was dispatched, the second `get` returns `"name-1"`, and the second `dispatch` does not call `batchNames` because the result of `1` is stored.

### 16.2. Engaging DataLoaders with a service

#### 16.2.1. Description

A DataLoader is registered in the `graphql:Context` of a request. A field engages the DataLoaders through a prefetch method that runs before the field is resolved, so that the keys of all fields of one level are collected before any of them is loaded.

#### 16.2.2. Configuration

| Field | Type | Default | Meaning |
|---|---|---|---|
| `prefetchMethodName` of `@graphql:ResourceConfig` | `string` | absent | The name of the prefetch method of the field. When absent, the name is derived as described in rule 3. The field has no effect on a `subscribe` resource. |

#### 16.2.3. Behaviour

1. `Context.registerDataLoader(key, dataloader)` registers a DataLoader under a string key in that context. Registering again under the same key replaces the DataLoader. `Context.getDataLoader(key)` returns the DataLoader registered under `key`, and panics if none is registered. A DataLoader instance that is registered in the contexts of several requests keeps its collected keys and stored results across those requests ([section 10](#10-context)).
2. A prefetch method is a method, not a resource method, of the service object or service class that declares the field. Its parameters are the `graphql:Context` and any of the parameters of the field method, each with the same name and type. It returns `()`.
3. For a field whose method is named `N` (the field name for a remote method, and the field name of the resource path for a resource method), the prefetch method name is the value of `prefetchMethodName` when it is configured. Otherwise it is `pre` followed by `N` with its first character replaced by its uppercase form when that character is a lowercase ASCII letter. For example, the field `books` has the default prefetch method `preBooks`, and `noctx` has `preNoctx`.
4. A field has a prefetch method when the declaring object has a method with the prefetch method name. A field without one is resolved without deferral. A method configured with `prefetchMethodName` that does not exist is a compile-time error ([16.2.4.](#1624-compile-time-validation)).
5. When the engine resolves a field that has a prefetch method, it calls the prefetch method immediately, with the `graphql:Context` and the values of the field arguments that match its parameters, and defers the resolution of the field. The prefetch method is called once for each occurrence of the field in the response: once for each alias and once for each element of a list. It applies to `query` and `mutation` fields.
6. After the selection of the operation has been executed, the engine repeats the following round until no deferred field remains. It dispatches every DataLoader registered in the context, concurrently, and then resolves all deferred fields, concurrently. A field that is resolved in a round can defer further fields, which are resolved in the next round.
7. A deferred field is resolved only after the prefetch method of every field of its round returned and the DataLoaders were dispatched. Therefore the keys added by the prefetch methods of all fields of a round are loaded by one call of each load function, even when the fields have different parents or come from different top-level fields of the document.
8. The engine dispatches DataLoaders only for operations that contain a deferred field. A field without a prefetch method that uses a DataLoader has to call `dispatch` itself.
9. A deferred field that resolves to an error gives the same response as the same field without a prefetch method.
10. After each event of a subscription, the engine calls `clearAll` on every DataLoader registered in the context.
11. A panic raised by a prefetch method is not converted to an error of the field.
12. The order in which the keys of one round are added is _unspecified_ when the prefetch methods run concurrently, and so is the order of the keys in the batch.

#### 16.2.4. Compile-time validation

| Diagnostic | Condition |
|---|---|
| `GRAPHQL_141` | The prefetch method has no parameter of type `graphql:Context`. |
| `GRAPHQL_142` | A parameter of the prefetch method, other than the `graphql:Context`, has no parameter with the same name and type in the field method. |
| `GRAPHQL_143` | The prefetch method returns a type other than `()`. |
| `GRAPHQL_144` | `prefetchMethodName` names a method that does not exist. |
| `GRAPHQL_145` | `prefetchMethodName` is configured on a `subscribe` resource. |
| `GRAPHQL_202` | The value of `prefetchMethodName` is not a string literal, so it cannot be checked. This is a warning. |

The checks run for the root service and for the service classes reachable from it. A prefetch method found by the default name is validated, and its absence is not an error. The compiler does not reject a missing `graphql:Context` parameter or other violations of a method that is not found by name.

#### 16.2.5. Errors

| Condition | Result |
|---|---|
| `getDataLoader` with an unregistered key | Panic. |
| The load function fails | The error is stored for the keys, and `get` returns it. The resolver that calls `get` can return it as the field error. |
| A prefetch method panics | Not converted to a field error. |

#### 16.2.6. Interactions

- The field-level cache ([17.1.](#171-server-side-cache)) is consulted when the deferred field is resolved, so a cache hit does not call the field method. The prefetch method has already run.
- Interceptors apply to the field when it is resolved, after the prefetch method.

#### 16.2.7. Example: Batching the names of a list

Each `Item` has the prefetch method `preName` for the field `name`. For the document `{ items { name } }`, the three prefetch methods add three keys and the batch function is called once. It illustrates rules 3, 5 and 7 of [16.2.3.](#1623-behaviour).

```ballerina
import ballerina/graphql;
import ballerina/graphql.dataloader;
import ballerina/http;

isolated function batchNames(readonly & anydata[] ids) returns anydata[]|error {
    return ids.'map(id => "name-" + id.toString());
}

isolated function initContext(http:RequestContext requestContext, http:Request request) returns graphql:Context {
    graphql:Context context = new;
    context.registerDataLoader("names", new dataloader:DefaultDataLoader(batchNames));
    return context;
}

isolated distinct service class Item {
    private final int id;

    isolated function init(int id) {
        self.id = id;
    }

    isolated function preName(graphql:Context context) {
        context.getDataLoader("names").add(self.id);
    }

    isolated resource function get name(graphql:Context context) returns string|error {
        return context.getDataLoader("names").get(self.id);
    }
}

@graphql:ServiceConfig {
    contextInit: initContext
}
service /items on new graphql:Listener(9090) {
    isolated resource function get items() returns Item[] => [new Item(1), new Item(2), new Item(3)];
}
```

## 17. Caching

### 17.1. Server-side cache

#### 17.1.1. Description

A service can cache the values of the fields of `query` operations in memory. The cache is enabled for all query fields of a service by the operation-level configuration, or for individual fields by the field-level configuration.

#### 17.1.2. Configuration

The configuration record `graphql:ServerCacheConfig` is used in two places: the `cacheConfig` field of `@graphql:ServiceConfig` (operation-level) and the `cacheConfig` field of `@graphql:ResourceConfig` (field-level). Both fields are absent by default.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | `boolean` | `true` | Whether the fields covered by this configuration are cached. The configuration itself is optional, and giving `cacheConfig: {}` enables the cache with the other defaults. |
| `maxAge` | `decimal` | `60` | The time in seconds for which a stored value is used. A value less than or equal to `0` means that no value is ever stored. A fractional value, such as `0.5`, is accepted. |
| `maxSize` | `int` | `120` | The capacity of the cache in entries. It MUST be at least `1`. The behaviour for a smaller value is _unspecified_. Which `maxSize` takes effect is specified in rule 5. |

#### 17.1.3. Behaviour

1. Only the fields of `query` operations are cached. The fields of `mutation` and `subscription` operations are never cached.
2. An operation-level configuration with `enabled: true` is the configuration of every query field of the service. Without it, or with `enabled: false`, a field is cached only if a field-level configuration covers it.
3. A field-level configuration covers the field whose resource method it annotates and the fields below it. It replaces the configuration of the enclosing field as a whole: it is not merged with it, so a `maxAge` that is not given is `60`, not the inherited one. A configuration with `enabled: false` stops the caching of the field and of the fields below it, until a configuration that is enabled is reached again.
4. A service has one cache, shared by all its cached fields and by all requests to the service. A cached value is returned without executing the resolver, and without regard to who sent the request.
5. The capacity of the cache is the `maxSize` of the operation-level configuration when that configuration is enabled. Otherwise it is the greatest `maxSize` among the enabled field-level configurations of `get` resource methods that give a `maxSize` as an integer literal, with `120` for a configuration that gives none. When the operation-level configuration is enabled, the `maxSize` of field-level configurations is ignored.
6. When the cache is full and a value is stored, the least recently used entries are evicted.
7. When a cached field is resolved, a stored value that has not expired is used and the resolver is not executed. Otherwise the resolver is executed, and its value is stored with the `maxAge` of the configuration that covers the field, and used for the field.
8. A value is not stored if it is `()`, if it is an error, if `maxAge` is not greater than `0`, or if it is a part of a record that is already stored as a whole (rule 10).
9. The entries are keyed by the path of field names of the field, so aliases and the positions of list elements do not distinguish entries, and by the values of the arguments of the field and its ancestors. Requests for the same field with the same argument values use the same entry. How other requests are distinguished is _unspecified_.
10. If the value of a cached field is a record without optional fields, the whole record is stored in the entry of the field, and its subfields are not stored separately. A request for the same field with another selection is answered from the stored record. If the record type has optional fields, each subfield is cached separately, and the set of requested optional fields is a part of the key.
11. If a field returns a service object, the object is stored in the entry of the field, and each of its fields is cached according to its own configuration.
12. Interceptors run for every request, including those that are answered from the cache.
13. Two concurrent requests for a field that is not stored both execute the resolver. The later value replaces the earlier one.
14. The entries of a service are not shared with another service, including a service on the same listener.

#### 17.1.4. Compile-time validation

The diagnostic `GRAPHQL_148` is specified in [4.5. Compile-time validation](#45-compile-time-validation).


The `fieldCacheConfig` field is the compile-time summary of the field-level configurations (enabled when at least one is enabled, with the greatest `maxSize`), which rule 5 uses. No other diagnostic checks the cache configuration.

#### 17.1.5. Errors

| Condition | Result |
|---|---|
| The value is `()` or an error | Not stored. The field is resolved as usual, with the usual error handling ([section 9](#9-errors)). |
| `maxSize`, `maxAge` or the cache table is invalid | _Unspecified_ ([17.1.2.](#1712-configuration)). |
| Storing the value fails | The resolution of the field fails with the error of the cache. |

#### 17.1.6. Interactions

- The cache applies below interceptors ([section 12](#12-interceptors)): an interceptor that calls `context.resolve` is served from the cache, and the interceptor itself always runs.
- A DataLoader prefetch method of a field runs before the field is looked up in the cache ([16.2.](#162-engaging-dataloaders-with-a-service)).
- The cache is invalidated through the context ([17.2.](#172-cache-invalidation)).

#### 17.1.7. Example: Operation-level cache with a field override

With the configuration below, `a` is cached for 100 seconds, and `b` is cached for 1 second. Both take their capacity from the operation-level `maxSize` (rules 3, 5 and 7 of [17.1.3.](#1713-behaviour)).

```ballerina
import ballerina/graphql;

@graphql:ServiceConfig {
    cacheConfig: {maxAge: 100, maxSize: 50}
}
service /cached on new graphql:Listener(9090) {
    resource function get a(int x = 0) returns int => x;

    @graphql:ResourceConfig {
        cacheConfig: {maxAge: 1}
    }
    resource function get b(int x = 0) returns int => x;
}
```

#### 17.1.8. Example: Records and aliases

For the document `{ one: person { name } two: person { age } }`, the resolver of `person` runs once: the aliases do not distinguish entries, and the record, which has no optional fields, is stored as a whole (rules 9 and 10 of [17.1.3.](#1713-behaviour)).

```ballerina
import ballerina/graphql;

type Person record {|
    string name;
    int age;
|};

@graphql:ServiceConfig {
    cacheConfig: {}
}
service /people on new graphql:Listener(9090) {
    resource function get person() returns Person => {name: "Skyler", age: 45};
}
```

### 17.2. Cache invalidation

#### 17.2.1. Description

The `invalidate` and `invalidateAll` methods of `graphql:Context` remove entries of the server-side cache, so that the next request executes the resolver.

#### 17.2.2. Behaviour

1. `invalidate(path)` removes every entry of the cache of the service whose key starts with `path` followed by `.`. The path is made of field names, not aliases, separated by `.`, starting at the root field (for example `friends` or `friends.age`). Path `friends` also removes the entries of the fields below `friends`.
2. `invalidate` returns `()` also when no entry matches, and when `path` is empty.
3. `invalidateAll()` removes all entries of the cache of the service.
4. When the service has no cache, both methods return `()` and do nothing. The same holds for a `graphql:Context` that is not associated with a request that the service is executing.
5. An error raised by the cache while removing an entry is returned to the caller.
6. The removal applies to the cache that all requests share, so a following request from any client executes the resolver.

#### 17.2.3. Errors

| Condition | Result |
|---|---|
| No entry matches the path | `()`. |
| The cache fails while removing | The `error` of the cache is returned. |

#### 17.2.4. Example: Invalidating a field

The mutation removes the entries of the field `name`, so the next query executes the resolver (rules 1 and 2 of [17.2.2.](#1722-behaviour)).

```ballerina
import ballerina/graphql;

@graphql:ServiceConfig {
    cacheConfig: {}
}
service /names on new graphql:Listener(9090) {
    private string name = "initial";

    resource function get name() returns string => self.name;

    remote function setName(graphql:Context context, string name) returns string|error {
        self.name = name;
        check context.invalidate("name");
        return self.name;
    }
}
```

### 17.3. Document cache

#### 17.3.1. Description

The document cache keeps parsed documents, so a document that was seen before is not parsed again.

#### 17.3.2. Configuration

The `documentCacheConfig` field of `@graphql:ServiceConfig` has the type `graphql:DocumentCacheConfig`. It is absent by default, and the document cache is disabled then.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | `boolean` | `true` | Whether the document cache is enabled. Giving `documentCacheConfig: {}` enables it. |
| `maxSize` | `int` | `100` | The capacity of the cache in documents. It MUST be at least `1` when the cache is enabled. The behaviour for a smaller value is _unspecified_. A value is not checked while `enabled` is `false`. |

#### 17.3.3. Behaviour

1. Each service with an enabled document cache has its own cache, separate from the server-side cache of [17.1.](#171-server-side-cache) and shared by all requests to the service.
2. The key of a document is derived from the document text. Differences in whitespace, line breaks and comments between two documents do not change their keys, and the contents of string and block string values do.
3. If the cache has an entry for the key, the parsed document of that entry is used and the document is not parsed. Validation and execution run for every request. The variables of a request are not part of the key.
4. A document is stored only after it was parsed without syntax errors. A document with errors is not stored. If storing fails, the failure is logged at the `ERROR` level and the request goes on.
5. Entries do not expire. When the cache is full, the least recently used entry is evicted.
6. Whether two documents that differ in other ways than rule 2 share an entry is _unspecified_.

#### 17.3.4. Errors

| Condition | Result |
|---|---|
| The document has syntax errors | Not stored, and the request fails with the errors of the document ([section 7](#7-request-processing)). |
| Storing fails | Logged at the `ERROR` level, no effect on the response. |

#### 17.3.5. Example: Enabling the document cache

The service caches up to 20 parsed documents (rules 1 and 5 of [17.3.3.](#1733-behaviour)).

```ballerina
import ballerina/graphql;

@graphql:ServiceConfig {
    documentCacheConfig: {maxSize: 20}
}
service /profiles on new graphql:Listener(9090) {
    resource function get name() returns string => "Walter";
}
```

## 18. Validation limits

The service can limit the documents it accepts: by the depth of the query, by its complexity, by the use of introspection and by the constraints on input values. The configuration fields are fields of the `graphql:ServiceConfig` annotation of the service.

### 18.1. Query depth

#### 18.1.1. Description

The service rejects an operation whose depth exceeds a limit.

#### 18.1.2. Configuration

| Field           | Type   | Default | Meaning                                                                                                         |
|-----------------|--------|---------|-----------------------------------------------------------------------------------------------------------------|
| `maxQueryDepth` | `int`  | absent  | The maximum depth of an operation. Absent means no limit. A value that is less than `1` makes `attach` return a `graphql:Error`. |

#### 18.1.3. Behaviour

1. The depth of an operation is the largest number of nested fields on a path from the operation to a field that has no selection set. The fields of fragments count as fields of the place where the fragment is spread. For `{ a { b } }` the depth is 2.
2. The depth counts every field, including `__typename` and the fields of introspection, and counts the selections that `@skip` and `@include` remove.
3. The operation is valid when its depth is less than or equal to `maxQueryDepth`. Otherwise the validation reports one error, at the location of the operation.
4. The depth is checked for the selected operation only.
5. A `maxQueryDepth` that is absent places no limit on the depth.

#### 18.1.4. Errors

An operation that is too deep is reported as a validation error with status `400`.

#### 18.1.5. Interactions

- The depth is checked together with the other validation rules, see [Processing phases](#72-processing-phases).

#### 18.1.6. Example: Depth limit

With `maxQueryDepth: 3`, `{ prof { friend { name } } }` has depth 3 and is accepted. `{ prof { friend { friend { name } } } }` has depth 4 and is rejected with one error at line 1 column 1 (rules 1 and 3).

### 18.2. Query complexity

#### 18.2.1. Description

The service rejects, or logs, an operation whose complexity, the sum of the complexities of its fields, exceeds a limit.

#### 18.2.2. Configuration

The service configuration field `queryComplexityConfig` has the type `graphql:QueryComplexityConfig?`. Its default is absent, which disables the check.

| Field                    | Type      | Default | Meaning                                                                                                                       |
|--------------------------|-----------|---------|-------------------------------------------------------------------------------------------------------------------------------|
| `maxComplexity`          | `int`     | `100`   | The largest complexity that is accepted. `0` disables the check. A negative value makes `attach` return a `graphql:Error`.    |
| `defaultFieldComplexity` | `int`     | `1`     | The complexity of a field that has no complexity of its own. `0` is accepted. A negative value makes `attach` return a `graphql:Error`. |
| `warnOnly`               | `boolean` | `false` | `true` logs a warning and executes the operation when the limit is exceeded. `false` rejects the operation.                    |

The `complexity` field of the `graphql:ResourceConfig` annotation of a resource method or of a remote method is an `int` that is absent by default. It sets the complexity of the field. A negative value is invalid, and the handling of the invalid value is _unspecified_.

#### 18.2.3. Behaviour

1. The check runs only when `queryComplexityConfig` is present and `maxComplexity` is not `0`.
2. The complexity of an operation is the sum of the complexity of every field occurrence of the selected operation, including fields in fragments (once for each spread), aliased fields, fields that `@skip` and `@include` remove, `__typename` and the fields of introspection.
3. The complexity of a field is the `complexity` of its resource method or remote method when it has one, and `defaultFieldComplexity` otherwise.
4. A `complexity` is looked up by the name of the parent type and the name of the field. For a hierarchical resource path, the last two path segments identify the field, and the other segments get `defaultFieldComplexity`.
5. The fields of a record type have `defaultFieldComplexity`. The `complexity` of a field that is selected through an interface type is not used, and the field has `defaultFieldComplexity`; a method of a class that is selected through its own class type uses its `complexity`.
6. The complexity of a list is that of the field, independent of the number of elements.
7. The operation is accepted when its complexity is less than or equal to `maxComplexity`.
8. When the complexity is greater than `maxComplexity` and `warnOnly` is `false`, validation reports one error at the location of the operation, and the operation is not executed.
9. When it is greater and `warnOnly` is `true`, the service logs a warning at the `WARN` level and executes the operation.
10. The check applies to the selected operation of any kind.

#### 18.2.4. Compile-time validation

None. The complexity configuration is not checked at compile time.

#### 18.2.5. Errors

| Condition                                   | Result                                                         |
|---------------------------------------------|----------------------------------------------------------------|
| Negative `maxComplexity` or `defaultFieldComplexity` | `graphql:Error` returned by `attach` |
| Negative `complexity` of a field            | _unspecified_                                                  |
| Complexity above the limit, `warnOnly: false` | validation error, status `400` (rule 8)                      |
| Complexity above the limit, `warnOnly: true` | warning in the log, execution continues (rule 9)              |

#### 18.2.6. Interactions

- Validation reports a complexity error together with the other validation errors, see [Processing phases](#72-processing-phases).
- Introspection fields have `defaultFieldComplexity`, so a low limit can reject introspection queries.

#### 18.2.7. Example: Exceeding the limit

With `maxComplexity: 5` and a resource `p` of complexity `3`, `{ p { name age } }` has complexity 5 and is accepted, and `{ p { name age } a }` has complexity 6 and is rejected with one error at line 1 column 1 (rules 2, 3 and 7).

### 18.3. Introspection

#### 18.3.1. Description

The service can disable the introspection fields `__schema` and `__type`.

#### 18.3.2. Configuration

| Field           | Type      | Default | Meaning                                                                                       |
|-----------------|-----------|---------|-----------------------------------------------------------------------------------------------|
| `introspection` | `boolean` | `true`  | `true` allows `__schema` and `__type`. `false` rejects the operations that select them.       |

#### 18.3.3. Behaviour

1. When `introspection` is `true`, `__schema` and `__type(name: String!)` are fields of the `Query` type, and `__typename` is a field of every composite type.
2. When `introspection` is `false`, validation reports one error per occurrence of `__schema` or `__type` among the top-level selections of the operation, including the selections inside fragments, and including the occurrences that have an alias or that `@skip` removes. Each error is at the location of the field.
3. When `introspection` is `false`, `__typename` is still available.
4. The rule applies to the selected operation, whatever its kind.
5. `__type(name:)` with the name of a type that does not exist returns `null`.

#### 18.3.4. Errors

A rejected introspection field is a validation error with status `400`.

#### 18.3.5. Example: Disabled introspection

With `introspection: false`, `{ __type(name: "Profile") { kind } }` is rejected with one error at line 1 column 3 (rule 2), and `{ __typename }` returns `{"__typename": "Query"}` (rule 3).

### 18.4. Constraint validation

#### 18.4.1. Description

The service checks the constraints (the `ballerina/constraint` annotations) of the input values before it calls a method.

#### 18.4.2. Configuration

| Field        | Type      | Default | Meaning                                                                                   |
|--------------|-----------|---------|-------------------------------------------------------------------------------------------|
| `validation` | `boolean` | `true`  | `true` checks the constraints of the arguments. `false` does not check them.              |

#### 18.4.3. Behaviour

1. When `validation` is `true`, the service validates each argument that the request provides against the constraints of the parameter type, after the arguments are coerced to the parameter types and before the method is called.
2. When at least one argument violates a constraint, the method is not called and the field is `null`. One error is added to the response for each argument that violates a constraint, with the location of the field and the path of the field. The other fields of the operation are executed.
3. The status of such a response is `200`, because the check runs at execution.
4. When `validation` is `false`, no constraint is checked and the method is called.
5. The constraint check also applies to the arguments of subscribe resources, and does not apply to prefetch methods.

#### 18.4.4. Errors

A violation is an error of the response as stated in rule 2. The message names the field and the violated constraints and is _implementation-defined_.

#### 18.4.5. Interactions

- A constraint violation behaves as an error of the field, so the `null` propagation of [Response formatting](#79-response-formatting) applies.
- The conversion of `ID` arguments (see the type system section) happens at the same point and adds the error `ID cannot represent non ID value` in the same manner; only the first invalid value of an argument is reported.

#### 18.4.6. Example: Constraint violation

For an input record `CIn` with `@constraint:String {minLength: 2}` on `name`, `{ x(c: {name: "a", age: 20}) }` returns `x` as `null`, status `200`, and one error whose path is `["x"]` (rules 2 and 3). With `validation: false` the method is called (rule 4).

## 19. GraphiQL

### 19.1. GraphiQL client

#### 19.1.1. Description

A service can serve the GraphiQL client, a browser page that sends documents to the service. The client is enabled with the `graphiql` field of `@graphql:ServiceConfig`, which has the type `graphql:Graphiql`.

#### 19.1.2. Configuration

| Field | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | `boolean` | `false` | Whether the GraphiQL client is served for the service. |
| `path` | `string` | `"graphiql"` | The path at which the client is served. It is relative to the root of the listener, not to the base path of the service. The leading `/` is optional. A path with several segments is allowed. The path MUST be valid as the path part of a URL, otherwise `attach` returns an error ([19.1.3.](#1913-behaviour) rule 4). |
| `printUrl` | `boolean` | `true` | Whether the listener prints the URL of the client to the standard output when it starts. |

#### 19.1.3. Behaviour

1. When `enabled` is `true`, attaching the service to a listener also registers the client at `path` on the same listener. The client is served for `GET` requests with the content type `text/html`. Other methods get the status `405`.
2. A path with or without a leading or trailing `/` addresses the same client. For example `/ui`, `ui` and `ui/` serve the client of `path: "/ui"`.
3. The page sends its documents to the URL `<scheme>://localhost:<port>/<base path>`. The scheme is `https` when the HTTP listener that the service uses has a `secureSocket`, and `http` otherwise. The host is always `localhost`. The base path is the one the service is attached with, and it is empty when the service is attached without a name.
4. If `path` is not valid as the path part of a URL (for example, it contains a space), `attach` returns the error `Invalid path provided for GraphiQL client`.
5. When the service has a subscription type, the page also gets the WebSocket URL `<ws or wss>://localhost:<port>/<base path>`, with `wss` for a secured listener. The page of a service without subscriptions does not get a WebSocket URL, and its content in that place is _implementation-defined_.
6. If another service is already registered at the path of the client on the listener, including the client of another service with the default path, `attach` returns the error `Error occurred while attaching the GraphiQL endpoint`. Two services with the client enabled on one listener therefore need different paths. A client path equal to the base path of its own service has the same result.
7. The state of the listener after `attach` returned an error is _unspecified_.
8. `detach` of the service removes its GraphiQL client together with the GraphQL endpoint.
9. When the listener starts and the most recent call of `attach` was for a service with the client enabled and `printUrl` set to `true`, the listener prints the line `GraphiQL client ready at <scheme>://localhost:<port>/<path without leading />` to the standard output. Only the service of the most recent `attach` is considered, and this is true even when that call returned an error.
10. The page loads its scripts and style sheets from `https://unpkg.com` when it is opened in a browser.
11. The CORS configuration of the service applies to the client path. Whether the authentication configuration of the service applies to the client path is _unspecified_.

#### 19.1.4. Errors

| Condition | Error |
|---|---|
| Invalid `path` | `graphql:Error` from `attach`: `Invalid path provided for GraphiQL client`. |
| Path already registered on the listener | `graphql:Error` from `attach`: `Error occurred while attaching the GraphiQL endpoint`, with the error of the HTTP listener as its cause. |
| The page cannot be loaded from the resources | An internal server error response with the message of the failure. |

#### 19.1.5. Interactions

- The client is registered with the HTTP listener of the service, so it uses the same port, HTTP version and secure socket settings ([section 3](#3-listener)).
- Attaching a service with subscriptions requires HTTP/1.1 on the listener, as for any such service ([section 13](#13-subscriptions)).

#### 19.1.6. Example: Client path

With this configuration the client is served at `/tools/gq` and, because `printUrl` is `false`, the listener prints no URL when it starts (rules 1, 2 and 9 of [19.1.3.](#1913-behaviour)).

```ballerina
import ballerina/graphql;

@graphql:ServiceConfig {
    graphiql: {enabled: true, path: "tools/gq", printUrl: false}
}
service /graphql on new graphql:Listener(9090) {
    resource function get hello() returns string => "hello";
}
```

## 20. Observability

### 20.1. Enabling observability

#### 20.1.1. Description

A GraphQL service reports metrics and traces through the observability support of the Ballerina runtime, and logs through `ballerina/log`.

#### 20.1.2. Configuration

Metrics and tracing are configured with the runtime configuration of the `ballerina/observe` module and by the observability option of the build, not by the GraphQL module. The GraphQL module has no configuration of its own for observability.

#### 20.1.3. Behaviour

1. The GraphQL module collects metrics tags only when the program is built with observability included and the observability support reports metrics as enabled when the module is initialized. It creates trace contexts only when tracing is reported as enabled. Otherwise it does neither.
2. The values of these settings are read once, when the module is initialized.

### 20.2. Metrics

#### 20.2.1. Description

The GraphQL module adds tags to the metrics that the runtime keeps for the HTTP request of a GraphQL operation, so that the metrics can be grouped by the operation and its outcome.

#### 20.2.2. Behaviour

1. A request whose document is processed adds the following tags to the metrics of the request.

    | Tag | Value |
    |---|---|
    | `graphql_service_operation_name` | The `operationName` of the request, or `anonymous` when the request has none. |
    | `graphql_service_operation_type` | `query`, `mutation` or `subscription`: the kind of the selected operation. The tag is added only when the document is parsed and validated successfully. |
    | `graphql_service_errors` | `graphql_service_parsing_error` when the document cannot be parsed, `graphql_service_validation_error` when validation fails, `graphql_service_execution_error` when the response of the execution contains errors. The tag is absent for a request without errors. |
    | `graphql_service_field_name` | The name of a resolved field qualified with its parent type, such as `Query.hello` or `Person.name`. Fields of introspection and `__typename` are not tagged. |

2. When a request resolves more than one field, the metrics of the request carry one `graphql_service_field_name` value, and which one is _unspecified_.
3. The tags are added to the metrics that the runtime already keeps for the HTTP request, such as `requests_total`, `response_time_seconds` and `response_errors_total`. The module does not define metrics of its own. The reporter that publishes them (for example Prometheus) is chosen by the runtime configuration.

#### 20.2.3. Example: Tags of a query

The request `{"query": "query Hello { hello }", "operationName": "Hello"}` against a field `hello` of `Query` is tagged with `graphql_service_operation_name=Hello`, `graphql_service_operation_type=query` and `graphql_service_field_name=Query.hello`, and with no error tag (rule 1 of [20.2.2.](#2022-behaviour)).

### 20.3. Tracing

#### 20.3.1. Description

When tracing is enabled, the processing of a document is traced as nested observations, so that a trace shows the time spent in validation, in execution and in the individual resolvers.

#### 20.3.2. Behaviour

1. The processing of a request is observed as two consecutive observations with the service name `graphql:Document`: `validation`, and `execution` with the kind of the operation as its operation type. The observations carry the protocol tag `graphql`.
2. The observations of the resolvers invoked during execution are children of the observation that is current when they are invoked: of `execution` for root fields, of the interceptor or parent field otherwise.
3. The execution of a field interceptor or service interceptor, of a prefetch method, and of a field served by the cache are observed with the names of the interceptor, the prefetch method, and `<field name>.cache` respectively.
4. The attributes of the observations other than those in rules 1 and 3 are _implementation-defined_.

### 20.4. Logging

#### 20.4.1. Description

The module logs through `ballerina/log`, in the module `ballerina/graphql`.

#### 20.4.2. Behaviour

1. An error reported for a field is logged at the `ERROR` level with the message of the error and its stack trace. The error can be returned by a resolver, a prefetch method, a reference resolver or an interceptor.
2. An error reported for a field whose detail is a `graphql:ErrorDetail` with `extensions` is logged at the `DEBUG` level, with the message and the extensions as JSON and without a stack trace.
3. A failure of the validation of the input constraints of a field is logged at the `ERROR` level with the message `Input validation failed in the field "<alias>": <message>`. A failure of the validation of an `ID` input is logged at the `ERROR` level with the message `ID cannot represent non ID value: <message>`.
4. A failure to store a parsed document in the document cache is logged at the `ERROR` level with the message `Failed to cache the document.`
5. Attaching a service with subscriptions to a listener that the module creates from a port logs the warning `GraphQL is using HTTP 1.1 since the schema contains a subscription type`.
6. Whether other events are logged, and the messages in rules 3 to 5 beyond those given, are _implementation-defined_.

#### 20.4.3. Example: Logging of field errors

A resolver that returns `error("not found")` produces an `ERROR` entry with the stack trace. A resolver that returns `error graphql:ServiceError("not found", message = "not found", extensions = {code: "NOT_FOUND"})` produces a `DEBUG` entry with the extensions and no stack trace (rules 1 and 2 of [20.4.2.](#2042-behaviour)).

## 21. Client

The `graphql:Client` object sends GraphQL operations to a remote GraphQL service. Queries and mutations travel over HTTP; subscriptions travel over a WebSocket connection that uses the `graphql-transport-ws` subprotocol. The client is `isolated`: its methods can be called concurrently.

### 21.1. Initialisation

#### 21.1.1. Description

Creating a client builds the underlying HTTP client from the configuration, validates the subscription configuration and derives the WebSocket URL. No WebSocket connection is opened at initialisation.

#### 21.1.2. Configuration

The client is created from a service URL and a `ClientConfiguration`. The HTTP-related fields are copied, field by field, into an `http:ClientConfiguration`; each of those fields has the type and defaults of the same-named `http` record (the GraphQL record types `ClientHttp1Settings`, `FollowRedirects`, `PoolConfiguration`, `CacheConfig`, `CircuitBreakerConfig`, `RetryConfig`, `CookieConfig`, `ResponseLimitConfigs`, `ClientSecureSocket` and `ProxyConfig` each include the same-named `http` record). Their semantics are those of the `http` module.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `http1Settings` | `ClientHttp1Settings` | `{}` | Passed to the HTTP client as `http1Settings`. |
| `timeout` | `decimal` | `60` | Seconds to wait for an HTTP response; passed to the HTTP client. Applies to each HTTP request; it does not apply to the subscription connection (see [21.4.2](#2142-configuration)). |
| `forwarded` | `string` | `"disable"` | Passed to the HTTP client. |
| `followRedirects` | `FollowRedirects?` | absent | Passed to the HTTP client. |
| `poolConfig` | `PoolConfiguration?` | absent | Passed to the HTTP client. |
| `cache` | `CacheConfig` | `{}` | Passed to the HTTP client. |
| `compression` | `Compression` | `COMPRESSION_AUTO` | Passed to the HTTP client. |
| `auth` | `ClientAuthConfig?` | absent | Passed to the HTTP client; see [22.3](#223-client-authentication). |
| `circuitBreaker` | `CircuitBreakerConfig?` | absent | Passed to the HTTP client. |
| `retryConfig` | `RetryConfig?` | absent | Passed to the HTTP client. |
| `cookieConfig` | `CookieConfig?` | absent | Passed to the HTTP client. |
| `responseLimits` | `ResponseLimitConfigs` | `{}` | Passed to the HTTP client. |
| `secureSocket` | `ClientSecureSocket?` | absent | Passed to the HTTP client; see [22.4](#224-tls-and-mutual-tls). |
| `proxy` | `ProxyConfig?` | absent | Passed to the HTTP client. |
| `validation` | `boolean` | `true` | Passed to the HTTP client. It has no effect on data binding to the target type (see [21.3](#213-data-binding)). |
| `subscription` | `WebSocketConfiguration?` | absent | Configuration of the subscription connection; absent is equivalent to `{}` (all defaults), and subscriptions remain available. See [21.4.2](#2142-configuration). |

The HTTP version of the underlying HTTP client is always HTTP/1.1; it is not configurable. Other fields of `http:ClientConfiguration` are not exposed and keep their `http` defaults.

#### 21.1.3. Behaviour

1. The client sends every query and mutation as an HTTP request to the service URL given at initialisation; the service URL is used as given, including its path.
2. Initialisation performs the following steps in order and returns the error of the first step that fails: creating the HTTP client; validating `subscription.reconnect` (when present); validating `subscription.keepAlive`; deriving the WebSocket URL.
3. When the HTTP client cannot be created, initialisation returns an `HttpError` whose cause is the `http` error and whose `body` detail is `()`. For example, a malformed service URL fails in this way.
4. The reconnection configuration, the keep-alive configuration and the WebSocket URL are validated at initialisation, whether or not `subscribe` is ever called. The validation rules are stated in [21.4.2](#2142-configuration); a violation returns a `ClientError` (not a subtype).
5. The WebSocket URL is derived from `subscription.serviceUrl` when present, otherwise from the service URL, as follows. A URL beginning with `ws://` or `wss://` is used unchanged. A URL beginning with `http://` or `https://` has that prefix replaced by `ws://` or `wss://` respectively. A URL without the substring `://` is prefixed with `ws://`. Any other URL (including one whose scheme differs only in letter case, or uses another scheme) makes initialisation return a `ClientError`. The comparisons are case-sensitive.
6. The client keeps one WebSocket connection at most, created by the first `subscribe` call (see [21.4.3](#2143-subscribing)).

#### 21.1.4. Errors

| Condition | Error |
|---|---|
| The HTTP client cannot be created | `HttpError` |
| Invalid `reconnect` or `keepAlive` configuration | `ClientError` |
| The WebSocket URL cannot be derived | `ClientError` |

#### 21.1.5. Interactions

- `auth` and `secureSocket` apply to the HTTP client only; the subscription connection has separate settings (see [22.3](#223-client-authentication) and [22.4](#224-tls-and-mutual-tls)).
- `timeout`, `retryConfig`, `circuitBreaker` and the other HTTP fields do not apply to the subscription connection.

#### 21.1.6. Example: WebSocket URL derivation

This example illustrates rule 5.

```ballerina
graphql:Client c1 = check new ("https://api.example.com/graphql");
// subscriptions connect to wss://api.example.com/graphql

graphql:Client c2 = check new ("http://localhost:9090/graphql",
    subscription = {serviceUrl: "ws://localhost:9091/events"});
// subscriptions connect to ws://localhost:9091/events

graphql:Client|error c3 = new ("ftp://localhost:9090/graphql");
// c3 is a graphql:ClientError: no WebSocket URL can be derived
```

### 21.2. Query and mutation operations

#### 21.2.1. Description

`query` and `mutate` send one GraphQL operation over HTTP and bind the response to a target type. Each method accepts only operations of its own kind.

#### 21.2.2. Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `document` | `string` | Required | The GraphQL document. |
| `variables` | `map<anydata>?` | `()` | The variables; converted with `toJson`. `()` is sent as JSON `null`. |
| `operationName` | `string?` | `()` | The name of the operation to execute. `()` is sent as JSON `null`. |
| `headers` | `map<string\|string[]>?` | `()` | Additional HTTP headers for this request. |
| `targetType` | `typedesc<GenericResponseWithErrors\|record {}>` | inferred | The type the response is bound to; when omitted it is inferred from the expected type of the call. See [21.3](#213-data-binding). |

`subscribe` has no `headers` parameter (see [21.4.3](#2143-subscribing)).

#### 21.2.3. Behaviour

1. When the client is closed (see [21.5](#215-closing-the-client)), the call returns a `ClientError` and sends nothing.
2. The client parses `document` with the GraphQL parser of the library before sending anything. A syntax error returns an `InvalidDocumentError` whose `errors` detail holds one `ErrorDetail` with the parser message and location, and whose cause is the parser error.
3. The client selects the operation to check. When `operationName` is present, the selected operation is the first operation of the document with that name; when no operation has that name the call returns an `InvalidDocumentError`. When `operationName` is absent, the selected operation is the only operation of the document; when the document does not contain exactly one operation (none, or several) the call returns an `InvalidDocumentError`. The `operationName` is checked even when the document contains a single anonymous operation.
4. When the kind of the selected operation differs from the kind the method accepts (`query` for `query` operations, `mutate` for `mutation` operations), the call returns an `InvalidDocumentError` with one `ErrorDetail` located at the operation, and sends nothing. Operations other than the selected one are not examined, and the document is not validated against the schema by the client; schema validation is performed by the server.
5. The request is an HTTP `POST` to the service URL with content type `application/json` and the JSON body `{"query": <document>, "variables": <variables or null>, "operationName": <operationName or null>}`. The entries of `headers` are added to the request.
6. When an HTTP client failure occurs (connection failure, timeout, TLS failure, malformed or unsupported response content, or a response status that the HTTP client reports as an error), the call returns an `HttpError` whose cause is the `http` error. When the failure is a status error, the `body` detail is the response payload; otherwise it is `()`.
7. When the response status is `400` and its JSON payload has an `errors` field that is an array of error details, the call returns an `InvalidDocumentError` whose `errors` detail is that array. A `400` response whose `errors` field is not such an array is _unspecified_. A response with any other error status is an `HttpError`, whether or not its payload has `errors`.
8. A response whose content type is not a JSON content type (for example `text/plain`) returns an `HttpError` whose `body` detail is `()`. JSON content types with a suffix, such as `application/graphql-response+json`, are accepted.
9. When the HTTP client returns a payload, the client binds it to the target type as specified in [21.3](#213-data-binding) and returns the bound value, or a `PayloadBindingError`. A response with status `200` that carries `errors` is not an error of the call: it is bound like any other response.
10. Redirect responses are handled by the HTTP client according to `followRedirects`; the client adds no behaviour.

#### 21.2.4. Errors

| Condition | Error |
|---|---|
| Client closed | `ClientError` |
| Document syntax error, unknown or ambiguous operation, operation kind mismatch | `InvalidDocumentError` |
| HTTP client failure, non-JSON content, error status | `HttpError` |
| Status `400` with GraphQL `errors` | `InvalidDocumentError` |
| Binding failure | `PayloadBindingError` |

All errors are returned to the caller.

#### 21.2.5. Interactions

- When `auth` is configured, the HTTP client sets the `Authorization` header from it, replacing any `Authorization` entry of `headers` (see [22.3](#223-client-authentication)).
- `retryConfig` and `circuitBreaker` wrap each HTTP request; their behaviour is that of the `http` module.
- Errors that a service returns with status `200` are visible only through binding; see [21.3](#213-data-binding).

#### 21.2.6. Example: Query with variables

This example illustrates rules 3 and 5.

```ballerina
type Result record {|
    *graphql:GenericResponseWithErrors;
    record {|record {|string name;|} country;|} data;
|};

Result r = check c->query(
    "query A($code: ID!) { country(code: $code) { name } } query B { x }",
    {code: "LK"}, "A");
```

The request body is `{"query": "...", "variables": {"code": "LK"}, "operationName": "A"}`.

#### 21.2.7. Example: Operation kind mismatch

This example illustrates rule 4.

```ballerina
Result|graphql:ClientError r = c->query("mutation { addCountry(name: \"LK\") { code } }");
// r is a graphql:InvalidDocumentError; no request was sent
```

### 21.3. Data binding

#### 21.3.1. Description

The client converts the JSON object of a GraphQL response (the object with the `data`, `errors` and `extensions` entries) into the target type.

#### 21.3.2. Behaviour

1. The whole response object is bound, not only its `data` entry; the target type models `data` itself.
2. The conversion uses the semantics of `lang.value:cloneWithType`: a closed record rejects entries it does not declare, a missing required field fails, `null` fails for a field whose type excludes `()`, and an open record keeps additional entries.
3. A target type that includes `GenericResponseWithErrors` receives `errors` as `ErrorDetail[]`. A closed target type that has no `errors` field cannot be bound to a response that has an `errors` entry; that is a binding failure. An open record, or a type with an `errors` field, can.
4. `GenericResponse` and `GenericResponseWithErrors` declare `data` as a record or a `map<json?>`; neither admits `()`. A response whose `data` is `null` (which a service sends when an error in a non-null field propagates to the root) therefore fails to bind to a type that includes either record. A target type that does not include them can declare `data` as nullable. A record that includes the generic types cannot redefine `data` as nullable.
5. A response without `data` binds when the target type makes `data` optional or is an open record.
6. A binding failure returns a `PayloadBindingError` whose cause is the conversion error. When the payload is a JSON object with an `errors` entry that converts to `ErrorDetail[]`, the error detail holds `errors`, `data` (the `data` entry or `()`) and `extensions` (the `extensions` entry when it is an object, otherwise `()`). In every other case, including a payload that is not a JSON object, the detail holds only `errors` with the value `()`.
7. Constraint annotations on the target type are not enforced during binding, whatever the value of the `validation` field of the client configuration.
8. The same rules apply to each event of a subscription (see [21.4.4](#2144-events-and-stream-termination)).

#### 21.3.3. Compile-time validation

The compiler rejects a call whose `targetType` is not a subtype of `GenericResponseWithErrors|record {}`, such as `json` or `string`, because of the parameter type. The compiler plugin of the library reports no diagnostic for the client.

#### 21.3.4. Errors

A binding failure is a `PayloadBindingError`, returned to the caller (or as the termination value of a subscription stream).

#### 21.3.5. Example: Nullable field and error recovery

This example illustrates rules 3, 4 and 6.

```ballerina
type Profile record {|string name; int? age;|};
type ProfileResponse record {|
    *graphql:GenericResponseWithErrors;
    record {|Profile profile;|} data;
|};

ProfileResponse|graphql:ClientError r = c->query("{ profile(id: 7) { name age } }");
if r is graphql:PayloadBindingError {
    graphql:ErrorDetail[]? errors = r.detail().errors;
    json? data = r.detail()?.data;
}
```

When the service answers `{"data": null, "errors": [...]}`, binding fails (rule 4) and the detail carries `errors` and `data` (rule 6).

### 21.4. Subscriptions

#### 21.4.1. Description

`subscribe` runs a subscription operation over a WebSocket connection and returns a stream of bound events. A client uses one connection for all its subscriptions, opened by the first `subscribe` call.

#### 21.4.2. Configuration

`WebSocketConfiguration` (the `subscription` field of `ClientConfiguration`):

| Field | Type | Default | Meaning |
|---|---|---|---|
| `serviceUrl` | `string?` | absent | The WebSocket URL. When absent it is derived from the service URL (see [21.1.3](#2113-behaviour), rule 5). |
| `connectionInitPayload` | `map<json>?` | absent | The `payload` of the `connection_init` message. When absent the message has no `payload`. |
| `connectionInitTimeout` | `decimal` | `60` | Seconds to wait for `connection_ack` after sending `connection_init`. It bounds only that wait; the WebSocket upgrade is bounded by `websocketConfig.handShakeTimeout`. The HTTP `timeout` does not apply. |
| `reconnect` | `ReconnectConfig?` | absent | Absent disables reconnection. |
| `pingMessageHandler` | `PingMessageHandler?` | absent | Handler of `ping` messages received from the server. Absent means the client answers each `ping` with a `pong`. |
| `keepAlive` | `KeepAliveConfig` | `{}` | Client-side keep-alive. |
| `websocketConfig` | `WebSocketClientConfiguration` | `{}` | Configuration of the underlying `websocket:Client`. |

`ReconnectConfig`:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `maxAttempts` | `int` | `5` | Number of reconnection attempts per outage. Must be greater than `0`. |
| `interval` | `decimal` | `1` | Seconds. Must not be negative. |
| `backOffFactor` | `float` | `2.0` | Multiplier applied per attempt. Must be greater than `0.0`. |
| `maxInterval` | `decimal` | `30` | Upper bound in seconds of the wait before an attempt. Must not be less than `interval`. |

`KeepAliveConfig`:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | `boolean` | `true` | Whether the client sends `ping` messages. When `false` the other two fields are not validated. |
| `pingInterval` | `decimal` | `15` | Seconds between `ping` messages. Must be greater than `0` when enabled. |
| `pongTimeout` | `decimal` | `15` | Seconds to wait for a `pong` after each `ping`. Must be greater than `0` when enabled. |

`WebSocketClientConfiguration` mirrors `websocket:ClientConfiguration` without `subProtocols`; it is passed to the `websocket:Client` with `subProtocols` set to `["graphql-transport-ws"]`:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `customHeaders` | `map<string>` | `{}` | Headers of the upgrade request. |
| `readTimeout` | `decimal` | `-1` | Read timeout in seconds. The value `-1` is replaced by `30`; any other value is passed through. A read timeout does not close the connection: the client retries the read. |
| `writeTimeout` | `decimal` | `-1` | Passed to the `websocket:Client`. |
| `secureSocket` | `websocket:ClientSecureSocket?` | absent | TLS settings of the WebSocket connection; see [22.4](#224-tls-and-mutual-tls). |
| `maxFrameSize` | `int` | `65536` | Passed to the `websocket:Client`. |
| `webSocketCompressionEnabled` | `boolean` | `true` | Passed to the `websocket:Client`. |
| `handShakeTimeout` | `decimal` | `300` | Seconds to wait for the upgrade response; passed to the `websocket:Client`. |
| `cookies` | `http:Cookie[]` | absent | Passed to the `websocket:Client`. |
| `auth` | `websocket:ClientAuthConfig` | absent | Authentication of the upgrade request. |
| `pingPongHandler` | `websocket:PingPongService` | absent | Handler of WebSocket ping and pong frames (not the protocol-level `ping` and `pong` messages). |
| `retryConfig` | `websocket:WebSocketRetryConfig?` | absent | Passed to the `websocket:Client`. |
| `validation` | `boolean` | `true` | Passed to the `websocket:Client`. |

The configuration is validated at initialisation ([21.1.3](#2113-behaviour), rule 4): `ReconnectConfig` violations and `KeepAliveConfig` violations return a `ClientError`; checks are made in the order `maxAttempts`, `interval`, `backOffFactor`, `maxInterval`, then `pingInterval`, `pongTimeout`.

#### 21.4.3. Subscribing

1. When the client is closed, `subscribe` returns a `ClientError`.
2. The document is checked as in [21.2.3](#2123-behaviour) rules 2 to 4, with the subscription kind required. A violation returns an `InvalidDocumentError`.
3. The subscription identifier is `id` when given, otherwise a generated UUID. When an active subscription of the client has the same identifier, `subscribe` returns a `SubscriptionError` and sends nothing. An identifier becomes reusable once its stream has ended or been closed.
4. When no connection exists and none is being established, `subscribe` opens a WebSocket connection to the WebSocket URL with the subprotocol `graphql-transport-ws`, sends `connection_init` (with `connectionInitPayload` when configured), and waits for `connection_ack` for up to `connectionInitTimeout` seconds. It then sends the `subscribe` message with the identifier and the payload `{query, variables, operationName}`, and returns the stream.
5. All subscriptions of a client share one connection. A `subscribe` call made while the connection is being established or re-established registers its operation and returns without opening a second connection; the operation is subscribed when the connection is established. When establishment fails, the streams of the operations waiting on it terminate with the same error.
6. A failure to open the connection, a failed or rejected upgrade, a server that closes the connection during the handshake, a first message that is not `connection_ack` (other than `ping` or `pong`), and a handshake that exceeds `connectionInitTimeout` each return a `SubscriptionError` whose cause, when there is one, is the underlying error. The `errors` detail is `()`. The client stays usable: a later `subscribe` opens a new connection.
7. During the handshake a `ping` message is answered as specified in [21.4.5](#2145-ping-and-keep-alive) and a `pong` message is ignored.
8. The client configuration `auth`, `secureSocket` and `timeout` do not apply to the WebSocket connection. The upgrade request carries the headers of `websocketConfig.customHeaders`, and `websocketConfig.auth` when configured. Connection-scoped credentials can be sent in `connectionInitPayload`.

#### 21.4.4. Events and stream termination

1. A `next` message with a payload for an active subscription yields one stream element: the payload bound to the target type as specified in [21.3](#213-data-binding).
2. A `complete` message ends the stream: `next` returns `()`. The subscription is removed.
3. An `error` message terminates the stream: `next` returns a `SubscriptionError` whose `errors` detail is the message payload when it is an array of error details, or the `errors` entry of the payload when the payload is an object with such an entry, and `()` otherwise. The subscription is removed.
4. A `next` message without a payload terminates the stream with a `SubscriptionError`. The `errors` detail is `()`.
5. A binding failure terminates the stream: `next` returns a `PayloadBindingError`, and the client unsubscribes (sends `complete` and removes the subscription).
6. A service reports an error raised while it produces an event as a `next` message whose payload has `data: null` and `errors`; such an event follows rule 5 for any target type that cannot bind `data: null` (see [21.3.2](#2132-behaviour), rule 4).
7. Messages that carry an unknown subscription identifier, messages of unknown type, and `next`, `error` or `complete` messages without a string identifier are ignored.
8. After a terminal value (`()` or an error) has been returned, `next` returns `()` without blocking. Events received before the terminal value are returned first.
9. The stream's `close` method unsubscribes: it removes the subscription, sends `complete`, ends the stream (`next` returns `()`), and keeps the connection for other subscriptions.
10. The connection is lost without a `complete` for the subscription: see [21.4.6](#2146-reconnection).

#### 21.4.5. Ping and keep-alive

1. When a `ping` message arrives and no `pingMessageHandler` is configured, the client sends `pong` (no payload).
2. When a `pingMessageHandler` is configured, the client does not answer; the handler is called in a separate strand with a `PingMessageCaller` and the `ping` payload (a map, or `()` when the payload is absent or not an object). The handler sends the answer by calling the caller's `pong` method with an optional payload; `pong` returns a `SubscriptionError` when the message cannot be sent. An error returned by the handler, or a panic in it, is logged and does not affect the connection.
3. When `keepAlive.enabled` is `true`, the client sends a `ping` message every `pingInterval` seconds from the moment the connection is established, and treats the connection as lost when no `pong` message arrives within `pongTimeout` seconds of a `ping`. Only a `pong` message resets the timer.
4. When the connection is lost by keep-alive timeout: if no subscription is active, the client closes the connection; otherwise, when `reconnect` is configured, it closes the connection and starts reconnection ([21.4.6](#2146-reconnection)), and when it is not configured, it terminates every active stream with a `SubscriptionError` and closes the connection.
5. When `keepAlive.enabled` is `false` the client sends no `ping` message and still answers the server's `ping` messages.

#### 21.4.6. Reconnection

1. When the connection fails abnormally (a read error other than a read timeout) and `reconnect` is not configured, every active stream is terminated with a `SubscriptionError`. The client holds no connection afterwards; a later `subscribe` opens a new one.
2. When `reconnect` is configured, the client runs up to `maxAttempts` attempts. Attempt `i` (counted from `0`) first waits `min(interval × backOffFactor^i, maxInterval)` seconds, then opens a connection and completes the handshake.
3. When an attempt succeeds, the client sends a `subscribe` message, with the original identifier and payload, for every active subscription, and the streams continue. Events produced during the outage are not replayed. The attempt count starts again at `0` for the next outage.
4. When an attempt fails, the next attempt follows. When all attempts fail, every active stream is terminated with a `SubscriptionError`, and the client holds no connection; a later `subscribe` opens a new one.
5. Reconnection applies to a connection that was established; it does not apply to a failure to establish the first connection ([21.4.3](#2143-subscribing), rule 6).
6. Closing the client during reconnection abandons it (see [21.5](#215-closing-the-client)). A subscription closed by the user is never resubscribed.
7. A `subscribe` call made during reconnection registers its operation and returns; the operation is subscribed when reconnection succeeds, or fails with the streams when it is exhausted.

#### 21.4.7. Errors

| Condition | Error |
|---|---|
| Client closed | `ClientError` |
| Document check failure | `InvalidDocumentError` |
| Duplicate identifier; connection, handshake or protocol failure; server `error` message; connection lost; keep-alive timeout; reconnection exhausted; `next` without payload | `SubscriptionError` |
| Event binding failure | `PayloadBindingError` |

Errors that occur before the stream exists are returned by `subscribe`; later ones are returned by the stream's `next`.

#### 21.4.8. Interactions

- Reconnection and keep-alive interact as specified in [21.4.5](#2145-ping-and-keep-alive) rule 4. The `websocketConfig.retryConfig` of the WebSocket client is independent of `reconnect`; their combination is _unspecified_.
- A service that requires authentication for subscriptions is reached with credentials in `websocketConfig` or `connectionInitPayload`; see [22.3](#223-client-authentication).

#### 21.4.9. Example: Reconnection delays

This example illustrates [21.4.6](#2146-reconnection) rule 2.

```ballerina
graphql:Client c = check new ("http://localhost:9090/g",
    subscription = {reconnect: {maxAttempts: 4, interval: 1, backOffFactor: 2.0, maxInterval: 5}});
```

The waits before attempts 0, 1, 2 and 3 are 1, 2, 4 and 5 seconds (the last is capped by `maxInterval`).

#### 21.4.10. Example: Consuming a subscription

This example illustrates [21.4.4](#2144-events-and-stream-termination) rules 1, 2 and 9.

```ballerina
type Counter record {|
    *graphql:GenericResponseWithErrors;
    record {|int counter;|} data?;
|};

stream<Counter, graphql:ClientError?> s = check c->subscribe("subscription { counter }");
record {|Counter value;|}|graphql:ClientError? n = s.next();
// n is a record with one event, a graphql:ClientError, or () when the service completed the subscription
check s.close();
```

### 21.5. Closing the client

#### 21.5.1. Description

`close` ends all subscriptions and the WebSocket connection of the client and marks the client as closed.

#### 21.5.2. Behaviour

1. The first `close` call marks the client closed. Calling `close` on a closed client does nothing and returns `()`.
2. When a connection exists, `close` sends a `complete` message for every active subscription and closes the connection with a normal closure, waiting at most 5 seconds for the close handshake. A failure to send or to complete the close handshake is logged and does not make `close` return an error.
3. `close` ends every active stream: `next` returns `()` after the events already received.
4. `close` abandons a reconnection in progress, and a connection being established when `close` is called is closed when the handshake completes.
5. After `close`, `query`, `mutate`, `subscribe`, `execute` and `executeWithType` return a `ClientError` and send nothing.
6. `close` does not close the HTTP client; there are no HTTP connections to release other than those of the HTTP client's pool.

#### 21.5.3. Errors

`close` returns `()` in every case above. The conditions under which it returns a `ClientError` are _unspecified_.

#### 21.5.4. Example: Close ends streams

This example illustrates rules 3 and 5.

```ballerina
stream<Counter, graphql:ClientError?> s = check c->subscribe("subscription { counter }");
check c->close();
// s.next() returns () once buffered events are consumed
Counter|graphql:ClientError r = c->query("{ greeting }");
// r is a graphql:ClientError
```

### 21.6. Deprecated operations

#### 21.6.1. Description

> **Deprecated:** `execute` since 1.19.0; `executeWithType` since 1.10.0. Use `query`, `mutate` and `subscribe`.

`execute` and `executeWithType` send a document over HTTP without a local check of the operation kind.

#### 21.6.2. Behaviour

1. Both methods return a `ClientError` when the client is closed. Neither parses the document nor checks the operation name or kind; the request is the HTTP request of [21.2.3](#2123-behaviour) rule 5, and the HTTP-level outcomes of rules 6 to 8 apply (an `InvalidDocumentError` arises only from a `400` response with `errors`).
2. `execute` accepts a target type that is a subtype of `GenericResponseWithErrors`, `record {}` or `json`, and converts the payload with the semantics of `cloneWithType`. A failure returns a `PayloadBindingError` as specified in [21.3.2](#2132-behaviour) rule 6. With `json` as the target type the raw payload is returned, including its `errors` entry.
3. `executeWithType` accepts a target type that is a subtype of `GenericResponse`, `record {}` or `json`. When the payload is not a JSON object, it returns a `RequestError`. When the payload has no `errors` entry, a binding failure returns a `RequestError` whose cause is the conversion error. When the payload has an `errors` entry, the payload is bound first, and the bound value is returned when binding succeeds; when binding fails, the call returns a `ServerError` whose detail holds `errors`, `data` and `extensions`, or a `RequestError` when `errors` does not convert to `ErrorDetail[]`.

#### 21.6.3. Errors

`ServerError` is deprecated with `executeWithType` and is returned by no other operation.

### 21.7. Client error types

#### 21.7.1. Description

All errors returned by the client are subtypes of `ClientError`.

#### 21.7.2. Error types

| Type | Supertype | Detail fields | Returned for |
|---|---|---|---|
| `ClientError` | `error` | none | Closed client; invalid reconnect, keep-alive or WebSocket URL configuration. |
| `RequestError` | `ClientError` | none | Payload errors of the deprecated `executeWithType`. |
| `HttpError` | `RequestError` | `body` (`anydata`) | HTTP-level failures ([21.2.3](#2123-behaviour) rules 6 and 8) and HTTP client creation failure. |
| `InvalidDocumentError` | `RequestError` | `errors` (`ErrorDetail[]?`) | Local document check failures and `400` responses with `errors`. |
| `PayloadBindingError` | `ClientError` | `data?` (`json?`), `errors` (`ErrorDetail[]?`), `extensions?` (`map<json>?`) | Binding failures. |
| `ServerError` (deprecated) | `ClientError` | `data?`, `errors` (`ErrorDetail[]`), `extensions?` | `executeWithType`. |
| `SubscriptionError` | `ClientError` | `errors` (`ErrorDetail[]?`) | Subscription failures ([21.4.7](#2147-errors)). |

The message text of each error is _implementation-defined_.

## 22. Authentication and TLS

Authentication and authorisation can be applied to a GraphQL service in two ways: declaratively, with the `auth` field of the `ServiceConfig` annotation ([22.1](#221-declarative-listener-authentication)), and imperatively, by user code that calls the authentication handlers of the `http` module ([22.2](#222-imperative-authentication)). A client authenticates with the `auth` field of its configuration ([22.3](#223-client-authentication)). Listeners and clients can use TLS and mutual TLS ([22.4](#224-tls-and-mutual-tls)).

### 22.1. Declarative listener authentication

#### 22.1.1. Description

The `auth` field of `ServiceConfig` lists authentication configurations. The library authenticates the `Authorization` header of each HTTP request to the service and optionally checks the scopes of the caller. Authentication uses the handlers of the `http` module; the library decides which configuration to apply and what response to send.

#### 22.1.2. Configuration

The field `auth` of `GraphqlServiceConfig` has the type `ListenerAuthConfig[]` and is absent by default. Each element is one of the following records. The nested configuration records include the records of the `auth`, `jwt` and `oauth2` modules; their fields and defaults are those of the included records.

| Record | Fields | Scheme | Handler used |
|---|---|---|---|
| `FileUserStoreConfigWithScopes` | `fileUserStoreConfig` (`FileUserStoreConfig`), `scopes?` | Basic | `http:ListenerFileUserStoreBasicAuthHandler` |
| `LdapUserStoreConfigWithScopes` | `ldapUserStoreConfig` (`LdapUserStoreConfig`), `scopes?` | Basic | `http:ListenerLdapUserStoreBasicAuthHandler` |
| `JwtValidatorConfigWithScopes` | `jwtValidatorConfig` (`JwtValidatorConfig`), `scopes?` | Bearer | `http:ListenerJwtAuthHandler` |
| `OAuth2IntrospectionConfigWithScopes` | `oauth2IntrospectionConfig` (`OAuth2IntrospectionConfig`), `scopes?` | Bearer | `http:ListenerOAuth2Handler` |

| Field | Type | Default | Meaning |
|---|---|---|---|
| `scopes` | `string\|string[]` | absent | Scopes required for authorisation. When absent, authentication alone suffices. Matching is that of the `http` handler for the scheme; an empty array is passed to the handler and rejects every authenticated caller. |
| `jwtValidatorConfig.scopeKey` | `string` | `"scope"` | The claim that holds the scopes of the JWT. |
| `oauth2IntrospectionConfig.scopeKey` | `string` | `"scope"` | The introspection response field that holds the scopes. |

#### 22.1.3. Behaviour

1. A service without `auth` performs no authentication.
2. For a service with `auth`, every `GET` and `POST` request to the service path is authenticated before the request payload is parsed, validated or executed. A rejected request executes no resolver.
3. A request without an `Authorization` header is rejected as unauthenticated.
4. The scheme is the text of the header before the first space, compared case-sensitively with `Basic` and `Bearer`. A header with another scheme is rejected as unauthenticated.
5. The configurations are tried in order. For the scheme `Basic`, configurations other than file user store and LDAP user store configurations are skipped; for `Bearer`, configurations other than JWT and OAuth2 introspection configurations are skipped.
6. A configuration for which authentication and authorisation succeed accepts the request, and no later configuration is tried. A configuration for which authentication fails is followed by the next one. A configuration for which authentication succeeds and authorisation fails ends the evaluation: the request is rejected as forbidden, and later configurations are not tried.
7. When no configuration accepts the request and none rejected it as forbidden (including when all were skipped, or when `auth` is empty), the request is rejected as unauthenticated.
8. A rejected request receives an HTTP response with status `401` when it is rejected as unauthenticated and `403` when it is rejected as forbidden, and a JSON payload `{"errors": [{"message": <text>}]}` with a single error. (The release answers `400` in both cases, see finding E8.) The text is _implementation-defined_; the current texts are "Required authentication information is either missing or not valid for the resource." for unauthenticated and "Access is denied to the requested resource. The user might not have enough permission." for forbidden.
9. Equal handler configurations share one handler instance for the whole program, across services and requests.
10. Whether declarative authentication applies to the WebSocket subscription connection of a service is _unspecified_. The order of the context initialiser relative to declarative authentication is _unspecified_.

#### 22.1.4. Errors

Authentication and authorisation failures are reported as HTTP responses (rule 8); no error value is returned to user code.

#### 22.1.5. Interactions

- The context initialiser (`contextInit`) is a separate mechanism; see [22.2](#222-imperative-authentication).
- The `Authorization` header sent by a client reaches the service unchanged; see [22.3](#223-client-authentication).
- The GraphiQL endpoint is a separate HTTP service and is not subject to `auth` (see [section 19](#19-graphiql)).

#### 22.1.6. Example: Multiple configurations

This example illustrates rules 5 to 7.

```ballerina
@graphql:ServiceConfig {
    auth: [
        {fileUserStoreConfig: {}, scopes: ["admin"]},
        {jwtValidatorConfig: {issuer: "wso2", audience: "ballerina", signatureConfig: {certFile: "public.crt"}}, scopes: "admin"}
    ]
}
service /g on l {
    resource function get greeting() returns string { return "hi"; }
}
```

A request with `Authorization: Bearer <jwt>` skips the first configuration and is evaluated against the second. With two Basic configurations `[{scopes: ["a"]}, {scopes: ["b"]}]`, a caller that has scope `b` but not `a` is rejected as forbidden by the first configuration, and the second is not tried.

### 22.2. Imperative authentication

#### 22.2.1. Description

User code authenticates and authorises requests by calling the handlers of the `http` module (for example `http:ListenerJwtAuthHandler`) from the context initialiser or from interceptors. The library does not call the handlers in this approach. `FileUserStoreConfig`, `LdapUserStoreConfig`, `JwtValidatorConfig` and `OAuth2IntrospectionConfig` are the configuration records those handlers accept.

#### 22.2.2. Behaviour

1. The context initialiser receives the `http:RequestContext` and the `http:Request` of the request, including its `Authorization` header.
2. When the context initialiser of an HTTP request returns an `AuthnError` or an `AuthzError`, the response has status `400` and the payload `{"errors": [<error detail>]}`. When it returns any other error, the response has status `500` and the same payload shape.
3. When the context initialiser of a WebSocket upgrade request returns an error, the upgrade is rejected and the client's `subscribe` fails with a `SubscriptionError`. The status code of the rejection is _unspecified_.
4. An error returned by an interceptor or a resolver is an ordinary field error (see [section 9](#9-errors)).

#### 22.2.3. Errors

`AuthnError` and `AuthzError` are distinct subtypes of `graphql:Error`. User code returns them from the context initialiser to mark a request as unauthenticated or unauthorised.

#### 22.2.4. Interactions

- Imperative authentication runs inside request processing; it does not replace declarative authentication, and the two can be combined.

#### 22.2.5. Example: Rejecting a request in the context initialiser

This example illustrates rule 2.

```ballerina
isolated function ctxInit(http:RequestContext rc, http:Request req) returns graphql:Context|error {
    if !req.hasHeader("Authorization") {
        return error graphql:AuthnError("missing credentials");
    }
    return new graphql:Context();
}
```

The response to a request without the header has status `400` and the payload `{"errors": [{"message": "missing credentials"}]}`.

### 22.3. Client authentication

#### 22.3.1. Description

The `auth` field of the client configuration makes the HTTP client authenticate every request it sends.

#### 22.3.2. Configuration

`auth` has the type `ClientAuthConfig?` and is absent by default. The variants include the like-named records of the `http` module, whose fields and defaults they share.

| Variant | Authorization header produced |
|---|---|
| `CredentialsConfig` (`username`, `password`) | `Basic <base64(username:password)>` |
| `BearerTokenConfig` (`token`) | `Bearer <token>` |
| `JwtIssuerConfig` | `Bearer <self-signed JWT>`, issued per the configuration |
| `OAuth2ClientCredentialsGrantConfig`, `OAuth2PasswordGrantConfig`, `OAuth2RefreshTokenGrantConfig`, `OAuth2JwtBearerGrantConfig` (the `OAuth2GrantConfig` union) | `Bearer <access token>`, obtained from the token endpoint |

#### 22.3.3. Behaviour

1. `auth` applies to the HTTP requests of `query`, `mutate`, `execute` and `executeWithType`.
2. The `Authorization` header produced from `auth` replaces an `Authorization` header supplied in the `headers` argument of a call.
3. `auth` does not apply to the WebSocket connection of subscriptions ([21.4.3](#2143-subscribing) rule 8).
4. A service rejection of the credentials is returned as specified in [21.2.3](#2123-behaviour) rule 7 (a `400` response with `errors` payload) or rule 6 (`HttpError` for other error statuses).
5. When a self-signed JWT cannot be issued (for example, the key file cannot be read), the call returns an `HttpError` whose cause is the `http` error.
6. A failure to obtain an OAuth2 token at client initialisation returns an error from initialisation ([21.1.3](#2113-behaviour) rule 3); the type of that error is _unspecified_.
7. The validation of credentials, token caching and refresh behaviour are those of the `http`, `jwt` and `oauth2` modules.

#### 22.3.4. Errors

See [21.7](#217-client-error-types).

#### 22.3.5. Interactions

- `secureSocket` is independent of `auth`; both can be set.

#### 22.3.6. Example: Client with credentials

This example illustrates rule 2.

```ballerina
graphql:Client c = check new ("http://localhost:9090/g", auth = {username: "bob", password: "bobpw"});
Result|graphql:ClientError r = c->query("{ greeting }", headers = {"Authorization": "Bearer other"});
```

The request carries the `Basic` header derived from `auth`.

### 22.4. TLS and mutual TLS

#### 22.4.1. Description

Listeners and clients can protect HTTP and WebSocket connections with TLS, and verify each other with certificates.

#### 22.4.2. Configuration

| Place | Field | Type | Default | Meaning |
|---|---|---|---|---|
| Listener | `ListenerConfiguration.secureSocket` | `ListenerSecureSocket?` | absent | Includes `http:ListenerSecureSocket`: `key` (required), `mutualSsl` (`verifyClient`, default `REQUIRE`, and `cert`), `protocol`, `certValidation`, `ciphers`, `shareSession`, `handshakeTimeout`, `sessionTimeout`. Absent means plain HTTP. |
| Client | `ClientConfiguration.secureSocket` | `ClientSecureSocket?` | absent | Includes `http:ClientSecureSocket`: `enable` (default `true`), `cert`, `key`, `protocol`, `certValidation`, `ciphers`, `verifyHostName` (default `true`), `shareSession`, `handshakeTimeout`, `sessionTimeout`, `serverName`. Applies to HTTP requests only. |
| Client | `subscription.websocketConfig.secureSocket` | `websocket:ClientSecureSocket?` | absent | TLS settings of the subscription connection. |

The semantics, defaults and special values of the sub-fields are those of the `http` and `websocket` records.

#### 22.4.3. Behaviour

1. A listener created from a port with `secureSocket` serves HTTPS, and its WebSocket service, when the schema has a subscription type, is served as `wss` on the same port. A listener without `secureSocket` serves HTTP and `ws`.
2. A listener created from an `http:Listener` uses the TLS settings of that listener. Passing configuration arguments together with an `http:Listener` is rejected at compile time (see [22.4.4](#2244-compile-time-validation)).
3. With `mutualSsl` and `verifyClient` set to `REQUIRE`, a client that presents no certificate trusted by `mutualSsl.cert` has its connection closed before any GraphQL processing, and the client call fails with an `HttpError`. With `OPTIONAL`, a client without a certificate is accepted, and a client with a trusted certificate is accepted.
4. A client request to an `https` URL verifies the server certificate against `secureSocket.cert` when present, otherwise against the default trust of the runtime. A failure to establish TLS returns an `HttpError` whose cause is the TLS error. A client that supplies `secureSocket.key` presents that certificate to the server, which enables mutual TLS.
5. A request with an `http` URL to a TLS port, or with an `https` URL to a plain port, fails with an `HttpError`.
6. The WebSocket connection uses `subscription.websocketConfig.secureSocket`, not `secureSocket`. A client configured with only `secureSocket` therefore cannot connect over `wss` to a server whose certificate the default trust does not accept: `subscribe` returns a `SubscriptionError`. Conversely, `websocketConfig.secureSocket` does not apply to HTTP requests.
7. The WebSocket URL scheme is `wss` when it is derived from an `https` URL ([21.1.3](#2113-behaviour) rule 5).

#### 22.4.4. Compile-time validation

The diagnostic `GRAPHQL_109` for a listener created from an `http:Listener` that also receives configuration arguments is specified in [3.4. Compile-time validation](#34-compile-time-validation).

#### 22.4.5. Errors

| Condition | Error |
|---|---|
| TLS failure of an HTTP request | `HttpError` |
| TLS failure of the subscription connection | `SubscriptionError` |
| Invalid listener TLS configuration (for example an unreadable key file) | `graphql:Error` from the listener (see [section 3](#3-listener)) |

#### 22.4.6. Interactions

- TLS is independent of authentication; mutual TLS authenticates the peer's certificate, and `auth` authenticates the request.
- A schema with a subscription type forces HTTP/1.1 on a listener created from a port (see [section 3](#3-listener)).

#### 22.4.7. Example: TLS for queries and subscriptions

This example illustrates rule 6.

```ballerina
graphql:Client c = check new ("https://localhost:9523/g",
    secureSocket = {cert: "ca.crt"},
    subscription = {websocketConfig: {secureSocket: {cert: "ca.crt"}}});
```

Without the `subscription` entry, queries succeed and `subscribe` fails when `ca.crt` is the only trust anchor of the server.


## 23. Security considerations

This section collects the security-relevant behaviour and defaults that are specified in the sections referenced. It does not add rules.

- A listener created from a port number serves plain HTTP unless `secureSocket` is configured ([3.2](#32-configuration), [22.4](#224-tls-and-mutual-tls)). Subscription connections use the TLS settings of the underlying HTTP listener.
- Authentication and authorisation of requests is configured with the `auth` field of the service configuration, or implemented in the context initialiser ([22.1](#221-declarative-listener-authentication), [22.2](#222-imperative-authentication)). When `auth` is absent, requests are not authenticated by the library.
- The depth of operations is not limited unless `maxQueryDepth` is configured, and the complexity limit applies only when a query complexity configuration is present ([18](#18-validation-limits)).
- Introspection is enabled by default and GraphiQL is disabled by default ([18.3](#183-introspection), [19](#19-graphiql)).
- Argument constraints declared with the `ballerina/constraint` module are checked by default ([18.4](#184-constraint-validation)).
- The client passes `auth` and `secureSocket` to the underlying HTTP client ([22.3](#223-client-authentication), [22.4](#224-tls-and-mutual-tls)).

## References

- [GraphQL specification, October 2021](https://spec.graphql.org/October2021/)
- [GraphQL over HTTP](https://graphql.github.io/graphql-over-http/)
- [GraphQL over WebSocket protocol (`graphql-transport-ws`)](https://github.com/enisdenjo/graphql-ws/blob/master/PROTOCOL.md)
- [Apollo Federation subgraph specification](https://www.apollographql.com/docs/federation/subgraph-spec/)
- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)
