# Introduction

Services are classes that hook into events that Discord sends. Through these events, you can run code on when a user joins, a message is sent, or many other different triggers.

These service classes are standard classes that use DI to inject dependencies into. These service classes are loaded in through the `Service` abstract classes being extended upon by it. This class is used so that the program can reflexively find the class, initialize it, and run the Initialize method that the Service class has marked as abstract.

All classes that have methods triggered by events must be in the Services folder. If you have a command linked to an event, it is recommended to split the class into two distinct parts, and inject them using DI. 

In the Initialize method, you are able to hook directly into objects. This method is only called once, once all the dependencies have been injected. It is in this method that you can assign methods for where delegates of objects will invoke. 

For example, you may wish to run a method whenever a user has joined. You are able to do this using the `DiscordSocketClient.UserJoined += YOUR_JOIN_METHOD` in the Initialize method. Thus, this join method will be run on a user joining.

For further reading, it is recommended that you read over the [Discord.Net Events documentation](https://docs.stillu.cc/guides/concepts/events.html).

These docs can also be used to find specific events and which classes they are fired in. These can be found in the [API Documentation](https://docs.stillu.cc/api/index.html). 