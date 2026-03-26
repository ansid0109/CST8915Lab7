# CST8915 Lab 7: Introduction to Kubernetes Basics

**Student Name**: Anoop Sidhu
**Student ID**: 040984994
**Course**: CST8915 Full-stack Cloud-native Development
**Semester**: Winter 2026

---
## Demo Video

🎥 [Watch Demo Video](https://youtu.be/IfrKst7ElMM)

---
## Technical Explanations

##### Is RabbitMQ is a stateless or stateful application?
- RabbitMQ is a stateful application because fundamentally, on a high level, it stores data that is then consumed by other services.

##### The implications of running RabbitMQ without persistent storage
- If the queue has items that are yet to be consumed and it goes down, the consumers will never be aware of this.

##### What happens when the RabbitMQ pod is deleted or restarted
- Items in the queue are lost, due to the ephemeral nature of containers and pods.

##### Potential solutions to this problem (research-based)
- Kubernetes provides a `StatefulSet` optional, so instead of a `deployment`, we can opt for that to make the data stored by RabbitMQ persistent. This is similar to `volumes` in docker.

##### Does using Azure Service Bus solve the issues identified with RabbitMQ Configuration in this Lab?
- Yes, as a managed service it takes away a lot of complexity associated with setting up persistent volumes and `StatefulSets`.