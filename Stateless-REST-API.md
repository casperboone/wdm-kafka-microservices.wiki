# Reasoning

In Kafka space partitioning is easy, but on the load balancer side this is not easy and having a stateless rest api would make it possible to scale the frontend of the application and this makes it possible to make the different microservice pure Kafka.

# Idea

There is a rest API which for every call produces an event on a specific kafka topic. The api service waits for a specific event and then returns the data required.

## Example

Create a new User:
```
POST : /users with data
Rest service creates an event UserCreatePayload with all the information.
Users service consumes UserCreatePayload payload
Users service creates a new user and assigns it an id 
Users service creates an event KafkaResponse with id from the payload
Rest service consumes KafkaResponse event and matches the id
Rest service returns a response to the user
```

# What's still needed

Currently there is also logic in the Rest controllers in the microservices, this would need to be moved to the Kafka consumers/producers.

The Rest service might need to listen for multiple events, for instance a success and failure event for a specific action.