# Introduction
This is a light service. In short, it just consumes a message from a topic in Kafka, publish this message to a group of subscribers, then the subscriber that is interested into consuming this message will consume it (the subscriber represents a company), handle it and send the new handled message to the company endpoint.
If a company did not specify a message structure, the default RtMD message structure will be sent.

# RtMD Message Structure
The structure of the RtMD message can be found in ----.
It is important to know that `companyUuid` is the UUID of the company. It is used by the subscriber to check if it is interested into consuming the message or ignore it.

# Subscriber
A subscriber is a class that implements `ISubscriber`. It represents a company that has the RtMD license. Every subscriber may have different data members. Mainly, these data members contain the UUID of the compnay and the information about the endpoint that is made by the company (uri, api token, or other authentication data).

Every subscriber validate the message that is published by the Broker. If the message has the same company UUID, then this subscriber will handle the message. Otherwise, it will be ignored.

If the subscriber is interested into consuming the message, it will map the message to match the structure that is requested by the company. Then, it will send the new mapped message as the body of a request that will be sent to the company defined endpoint.

# Adding a new subscriber
Before giving the license to the company, a subscriber that will represent the company in the RtMD must be created.
1. In ----, add the new company information (uuid, uri, apitoken, etc..).
2. In ----, add a new package for the new subscriber.
3. If a new message structure is asked by the company, add the new structure to the new package.
4. Add the new subscriber. It must implement `ISubscriber`.
> - `map` method: Receives an RtMD message. The function should handle the message to create the requested structure.
> - `validate` method: It only checks if the company UUID matches the one in the message.
> - `send` method: Receives `IBaseMessage` that contains the mapped message (output of `map` function). This method prepare the json object that will be sent to the company endpoint as the body of the request. After that, this method checks if the sending was successful, and logs an error if it was not.