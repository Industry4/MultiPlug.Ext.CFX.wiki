<p align="center">
  <img src="https://github.com/user-attachments/assets/ac5074d0-bd0d-4645-8fe6-c505068481cc" />
</p>

### What is CFX-2591
CFX-2591, the Connected Factory Exchange, is a implementation of open industry standard [IPC-2591](https://www.ipc.org/ipc-cfx). CFX-2591 uses AMQP 1.0 and data is encoded into JSON. Data is sent using both **publish/subscribe** (broadcast) and **request/response** (point to point) communication patterns.

### Broker Setup
* [Follow the Tutorial on the CFX website](https://www.ipc.org/ipc-cfx-amqp-version-10-guide)
* You will need to setup a **Exchange** know as a **Publish Channel** and a **Queue** known as a **Subscribe Channel**
* The Extension defaults are: Exchange: `/exchange/cfx` Queue: `/queue/cfxqueue` (RabbitMQ Syntax)
* Note: Within [RabbitMQ](https://www.rabbitmq.com/) these are just know as **cfx** and **cfxqueue**
