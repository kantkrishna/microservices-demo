---
title: "ADR-003: Use Python for Recommendation Engine"
date: "2023-11-02"
author: "Data Science Team"
---

# ADR-003: Use Python for Recommendation Engine

## Status
Accepted

## Context
The business requires a "You May Also Like" feature to display cross-sell items on product pages. This requires building a `RecommendationService`. While the majority of our high-throughput backend services (like `CheckoutService` and `ShippingService`) are written in Go for raw performance, the recommendation logic will eventually incorporate Machine Learning (ML) models to provide personalized product rankings based on user history.

## Decision
We will develop the `RecommendationService` using Python. 

While currently implementing a mocked/randomized algorithm, selecting Python immediately prepares the service to integrate with industry-standard ML libraries (e.g., TensorFlow, scikit-learn, pandas) in future iterations. The `RecommendationService` will consume gRPC calls from the `FrontendService`, subsequently calling the `ProductCatalogService` to retrieve product metadata before returning a filtered list of suggested item IDs.

## Consequences
* **Positive:** Access to the premier ecosystem of data science and machine learning libraries.
* **Negative:** Python's Global Interpreter Lock (GIL) and general execution speed make it slower than our Go microservices, requiring careful horizontal scaling.