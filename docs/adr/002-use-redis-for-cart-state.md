---
title: "ADR-002: Use Redis for Cart State Management"
date: "2023-10-15"
author: "Backend Engineering"
---

# ADR-002: Use Redis for Cart State Management

## Status
Accepted

## Context
The `CartService` is responsible for tracking the items a user intends to purchase. To conform to 12-factor app principles, the microservices themselves must be stateless so they can be horizontally scaled and destroyed by Kubernetes without data loss. However, user carts represent highly volatile, temporary state that needs extremely fast read/write speeds, making a traditional relational database a poor fit.

## Decision
We will use an external Redis caching layer (referred to locally as `RedisDB`) as the sole persistent data store for the `CartService`. 

The `CartService` (written in C#) will connect to `RedisDB` to quickly append items to a user's unique cart ID. When the `CheckoutService` initiates a purchase, it will retrieve the cart contents, process the payment, and subsequently issue a command to the `CartService` to wipe the cart data from Redis.

## Consequences
* **Positive:** Sub-millisecond latency for cart modifications. Easy to scale `CartService` pods independently of the data layer.
* **Negative:** If the Redis cluster crashes and is not backed up, all active user shopping carts will be lost.