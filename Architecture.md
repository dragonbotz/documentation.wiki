# Architecture
This page contains all the information you need to understand the project's architecture.

# Back-end architecture
The Back-end architecture is a [Microservices](https://en.wikipedia.org/wiki/Microservices) architecture. To learn more about **Microservices**, we recommend you to [read this short article](https://en.wikipedia.org/wiki/Microservices).

## Why Microservices?
As explained in this [short article](https://en.wikipedia.org/wiki/Microservices), Microservices architecture is a good way of implementing software to ensure high availability (low downtime), low coupling (each service is independent, if a service gets down, the others should not be impacted) and high platform interoperability.

During the past 4 years (as of 2023), **Dragon Bot Z** suffered from high downtime, (very) low platform interoperability and not very brightening performance. We hope Microservices architecture will help fix those issues.

# Front-end architecture
The architecture of the Front-end depends of the client that implements it, please refer to the client's documentation for more information.