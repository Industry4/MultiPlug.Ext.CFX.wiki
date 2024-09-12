<p align="center">
  <img title="Connected Factory Exchange CFX IPC-2591" src="https://github.com/user-attachments/assets/ac5074d0-bd0d-4645-8fe6-c505068481cc" />
</p>

### What is CFX-2591
CFX-2591, the Connected Factory Exchange, is a implementation of open industry standard [IPC-2591](https://www.ipc.org/ipc-cfx). CFX-2591 uses AMQP 1.0 and data is encoded into JSON. Data is sent using both **publish/subscribe** (broadcast) and **request/response** (point to point) communication patterns. An [Software development kit (SDK) is available](https://www.ipc.org/ipc-cfx-sdk-and-software-developer-resources).

### Broker Setup
* [Follow the Tutorial on the CFX website](https://www.ipc.org/ipc-cfx-amqp-version-10-guide)
* You will need to setup a **Exchange** know as a **Publish Channel** and a **Queue** known as a **Subscribe Channel**
* The Extension defaults are: Exchange: `/exchange/cfx` Queue: `/queue/cfxqueue` (RabbitMQ Syntax)
* Note: Within [RabbitMQ](https://www.rabbitmq.com/) these are just know as **cfx** and **cfxqueue**

### MultiPlug.Ext.CFX

MultiPlug.Ext.CFX.dll is a .NET [MultiPlug](https://www.multiplug.app/) Extension facilitating the connection of MultiPlug Events to CFX Messages and back again.

#### Can I use MultiPlug.Ext.CFX.dll in my own bespoke software?
* No. The .dll is an Extension of MultiPlug Edge Computing Platform and not a software development library. 

#### Who Maintains this Extension?
[4IR.UK British Systems](https://www.4ir.uk/) has created this extension for their own use but predicts it will be beneficial for the SMTA community. 

