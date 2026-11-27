## **YouTube Demo Video:** 

https://youtu.be/HGw80UW-YKY



## **Task 2: Investigate Azure Managed Services**

### **Investigate what Azure managed services could replace self-hosted MongoDB and RabbitMQ.**

#### **1. Azure managed service for self-hosted MongoDB:** 

**Azure DocumentDB** is a fully managed document database service on Azure that provides high compatibility with MongoDB clients and tools.

**Why it's a good fit**

- **Minimal code changes:** Azure DocumentDB is designed for MongoDB-compatible workloads and supports existing MongoDB tools, drivers, and applications. The makeline-service that writes orders to `orderdb` would mostly need only a new connection string, which could be stored in a Kubernetes Secret. 
- **Fewer operations tasks:** the service includes free backups up to 35 days, so we no longer have to manage the `mongodb-0` pod, its persistent volume or our own backups. 
- **Easy migration:** Azure DocumentDB provides multiple migration options for MongoDB workloads, including online migrations, native MongoDB tools.

**Problem it solves**
 At the moment, all order data sits in one self-managed pod. If that pod or its volume is lost, data can be lost too, and scaling or patching it is manual work. A managed database adds automatic backups, high availability and managed upgrades.

#### **2. Azure managed service for self-hosted RabbitMQ:** 

**Azure Service Bus** is a fully managed enterprise message broker with queues and publish/subscribe topics. The Azure Service Bus cloud service uses the AMQP 1.0 as its primary means of communication.

**Why it's a good fit**

- **Same messaging pattern:** in the pet store, order-service puts new orders on a queue, and makeline-service takes them off and processes them. Service Bus queues support this producer/consumer pattern directly, with reliable delivery, dead-lettering and retries.
- **Standard protocol:** you can use Service Bus from any AMQP 1.0 compliant protocol stack, so services that already use an AMQP 1.0 client can switch with limited changes. A service that uses RabbitMQ's default AMQP 0-9-1 protocol would need its messaging client changed. [microsoft](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-overview)
- **No broker to run:** we no longer need the `rabbitmq` StatefulSet, its plugins ConfigMap, or its management UI login.

**Problem it solves**
 A self-hosted RabbitMQ is a single point of failure inside the cluster. If its pod restarts, orders can be delayed or lost, and we have to handle scaling, upgrades and monitoring ourselves. Service Bus provides a highly available, durable queue as a managed service, so the team can focus on the application.



## Updated `aps-all-in-one-Task1.yaml` file used for Task 1

https://github.com/han00163/CST8915_Lab8/blob/main/Deployment%20Files/aps-all-in-one.yaml



## Updated `admin-tasks.yaml` with both simulator image tags

https://github.com/han00163/CST8915_Lab8/blob/main/Deployment%20Files/admin-tasks.yaml

