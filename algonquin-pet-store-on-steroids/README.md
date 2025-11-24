## 

Youtube link : https://youtu.be/l54K6wZE1Z0

## MongoDB persistence from task 02
MongoDB is also deployed as a StatefulSet, which gives it persistent storage and a stable identity.
So even if the MongoDB pod restarts, the database files stay in the volume, meaning all stored documents are kept.
    

## RabbitmQ persistence task 02
- RabbitMQ is deployed as a StatefulSet which means kubernetes gives it a fixed name and keeps its storage safe. So even if the RabbitMQ pod restarts or crashes; it keeps the same identity, same data, and the messages inside the orders queue wont dissappear. Unlike lab 07. 
This setup helps RabbitMQ not lose messages if the pod goes down. 