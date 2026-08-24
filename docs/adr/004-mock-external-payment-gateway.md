---
title: "ADR-004: Mock External Payment Gateway Integration"
date: "2024-01-20"
author: "Integration Team"
---

# ADR-004: Mock External Payment Gateway Integration

## Status
Proposed

## Context
During the checkout flow, the `CheckoutService` orchestrates multiple actions: checking inventory, reserving shipping, and processing payments. To process credit cards, we must communicate with an external Payment Gateway (e.g., Stripe, Adyen). Because this is currently a demonstration and testing environment, sending live HTTP requests to third-party APIs during CI/CD pipelines will result in rate limits and massive financial test data cleanup overhead.

## Decision
We will build a standalone `PaymentService` (written in Node.js) that wholly mocks the external gateway API. 

Instead of routing traffic to the public internet, the `CheckoutService` will make an internal gRPC call to the `PaymentService`. The `PaymentService` will accept the credit card payload, validate basic parameters (e.g., card number length, expiration date), and return a simulated success transaction ID. 

## Consequences
* **Positive:** CI/CD and load testing can run infinitely without triggering external API costs or rate limits.
* **Negative:** The mocked environment will not catch latency spikes, API drift, or authentication failures that would occur with a real external payment processor.