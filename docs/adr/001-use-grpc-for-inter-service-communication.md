---
title: "ADR-001: Use gRPC for Inter-Service Communication"
date: "2023-10-12"
author: "Architecture Team"
---

# ADR-001: Use gRPC for Inter-Service Communication

## Status
Accepted

## Context
Our Online Boutique application consists of 11 distinct microservices. The `FrontendService` acts as an API gateway, aggregating data from downstream services like the `ProductCatalogService`, `CartService`, and `CurrencyService` to render a single web page. Using standard HTTP/REST with JSON payloads introduces significant serialization overhead and latency, especially for nested requests triggered by the `CheckoutService`. We need a strictly typed, high-performance RPC framework to ensure rapid internal communication.

## Decision
We will use gRPC with Protocol Buffers (protobuf) for all synchronous inter-service communication within the cluster. 

Every service will expose a gRPC server and generate client stubs from a centralized `pb` (protobuf) definition folder. This enforces strict API contracts between services. The `FrontendService` will act as the sole HTTP/REST translation layer for external web traffic, immediately translating incoming requests into internal gRPC calls.

## Consequences
* **Positive:** Massive reduction in payload size and parsing latency. Strict, compile-time validation of inter-service contracts.
* **Negative:** Harder to manually debug network traffic using standard tools like `curl` or Postman compared to REST.