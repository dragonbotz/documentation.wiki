# Single character summon
## Usecase
Here is the usecase diagram of the Summon service:
![Usecase diagram](https://i.imgur.com/RnmcBcD.png)
It is huge, but it represents all the interactions between services for a single character summon.

As we can see in the above image, the Discord client makes an HTTP request to the Discord API Gateway (API Gateway dedicated to Discord client requests), then, the Discord API Gateway redirects the request to the **Summon service**, this service then asks the other services for the information it needs by making HTTP requests to the Service API Gateway.

## Sequence
Here is the sequence diagram of the above usecase diagram:
![Sequence diagram](https://i.imgur.com/pl94Ejb.png)
