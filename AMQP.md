# AMQP论文总结
## Introduction
## Transport
AMQP网络是由通过link连接的Node组成，Nodes是具有命名的实体，负责安全存储(Safe storage)和传递消息（delivery message）。message可以通过node发送，终止或者传递。

Link是连接两个node的单向通道(unidirectional route)。Link连接到Node的终端(terminus)。Terminus有两种类型: sources和targets，Terminus负责跟踪特定的incoming和outgoing的流量。sources负责outgoing，target负责incoming。

随着消息在AMQP网络中传播，安全存储(Safe storage)和传递消息（delivery message）的责任在其遇到的node之间转移。Link Protocol管理着sources和target之间transfer的责任。
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/4b363d31-f510-430b-9233-77b4455c3ceb)


Node存在于Container内，每个Container可能包含多个Node。AMQPNode的示例包括Producer、Consumer和queue。Producer和Consumer是Client中生成和处理消息的元素。queue是Broker中存储和转发消息的实体。Container的示例包括Broker和Client.
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/d998e285-dc0b-4066-9e7a-850fb067bad7)

AMQP传输规范定义了一种用于在AMQP网络中的Node之间传递消息的peer-to-peer协议。该规范部分不涉及任何类型Node的内部工作，只处理将messages从一个node明确地传输到另一个node的机制。


# AMQP问题
## Q: AMQP协议的目标是什么?
AMQP是用于业务消息传递的Internet协议

高级消息队列协议（AMQP）是一个用于在应用程序或组织之间传递业务消息的开放标准。它连接系统，为业务流程提供它们所需的信息，并可可靠地传输实现其目标的指令。

**关键功能**
AMQP跨以下方面进行连接：
组织 - 不同组织中的应用程序
技术 - 不同平台上的应用程序
时间 - 系统不需要同时可用
空间 - 在远距离或劣质网络上可靠运行
