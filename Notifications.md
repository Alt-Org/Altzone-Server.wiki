## About notifications

The server is capable of sending notifications. These notifications can be various, but mostly they contain information about certain events happening and registered on the server side such as player has completed a daily task or a new voting has been started.

## MQTT protocol

For the notifications mechanism to work a MQTT protocol is used. The MQTT protocol has 2 key components: publisher (=server) and subscriber (=client). The publisher can publish a message (= send notification) and the subscribers can listen and wait for the message to come.

The subscribers can listen to messages by using topics (= endpoints). When some message come to a specific topic, subscriber gets it. Topic is a unique string usually containing slashes (/) - separators. The separators are used for organizing the structure of the topics overall.

Subscriber can listen to a specific topic and also it can use a wildcard, for example to subscribe to all of the topics starting with a specific string, i.e. with "/clan" to listen to all notifications related to clans.

The messages coming from a topics can have any format, there are not restrictions for that.

More detailed description about MQTT can be found [here](https://mqtt.org/getting-started/)

## Notification mechanism on server

The notifications mechanism with topics structure and more built on the server can be found [here](https://github.com/Alt-Org/Altzone-Server/tree/main/doc/img/notifications)

## Supported MQTT topics

Below is a table with all the topics and their payloads implemented.

| Topic | Payload example |
| ----- | --------------- |
|       |                 |
