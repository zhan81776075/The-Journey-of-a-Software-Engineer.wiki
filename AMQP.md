# AMQP论文总结
## 2 Transport
### 2.1 Transport
AMQP网络是由通过link连接的Node组成，Nodes是具有命名的实体，负责安全存储(Safe storage)和传递消息（delivery message）。message可以通过node发送，终止或者传递。

Link是连接两个node的单向通道(unidirectional route)。Link连接到Node的终端(terminus)。Terminus有两种类型: sources和targets，Terminus负责跟踪特定的incoming和outgoing的流量。sources负责outgoing，target负责incoming。

随着消息在AMQP网络中传播，安全存储(Safe storage)和传递消息（delivery message）的责任在其遇到的node之间转移。Link Protocol管理着sources和target之间transfer的责任。
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/4b363d31-f510-430b-9233-77b4455c3ceb)


Node存在于Container内，每个Container可能包含多个Node。AMQPNode的示例包括Producer、Consumer和queue。Producer和Consumer是Client中生成和处理消息的元素。queue是Broker中存储和转发消息的实体。Container的示例包括Broker和Client.
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/d998e285-dc0b-4066-9e7a-850fb067bad7)

AMQP传输规范定义了一种用于在AMQP网络中的Node之间传递消息的peer-to-peer协议。该规范部分不涉及任何类型Node的内部工作，只处理将messages从一个node明确地传输到另一个node的机制。

Container通过Connection进行通信。AMQP Connection由一个全双工、可靠有序的Frames组成。对于Connection的精确要求是，如果第n个Frames到达，则所有在n之前的Frames也必须已经到达。假设Connection是短暂的，并且可能因各种原因而失败，导致未知数量的Frames丢失，但它们仍然受到前述有序可靠性标准的约束。这类似于TCP或SCTP为字节流提供的保证，AMQP定义了一种Frames系统，用于将字节流解析为一系列用于建立AMQP Connection的Frames。

AMQP Connection被分为一定数量的独立的单向Channel。每个Frames都标有表示其父Channel的Channel number，每个Channel的Frame序列被多路复用到Connection的单个Channel序列中。

AMQP Session将两个单向Channel相关联，形成两个Containers之间的双向、顺序对话。单个Connection可以同时具有多个独立Sessions活动，最多达到协商的Channel限制。Connection和Session都被peer建模成endpoints. 这些endpoints存储关于所讨论的Connection或Session的本地和上次已知的远程状态。
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/05e031e0-45cf-4616-8a50-45653f8dd2f2)


Session为sources和targets之间的通信提供了上下文。Link endpoints将Terminus与Session Endpoint关联起来。在Session中，使用Link Protocal来建立sources和targets之间的链接，并在它们之间传输消息。单个Session可以同时关联任意数量的Links。
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/84830c30-e1f2-4be4-96e7-47967802ca69)

单个Frame是在网络上传输的工作单元。Connection具有协商的最大frame大小，允许字节流轻松地被重新组合成完整的frame主体，以下表列出了所有frame主体，并定义了哪些endpoint处理它们。
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/9b437fc3-c753-4d61-9026-f78acd17359b)

### 2.3 Framing
Frame被分为三个明确的区域：固定宽度的帧头部，可变宽度的扩展头部，以及可变宽度的帧体
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/8eac44d6-40e0-43ff-812c-b7503fda3a18)
* frame header: 帧头是每个帧之前的固定大小（8字节）的结构。帧头包括解析其余帧所需的必要信息，包括大小和类型信息。
* extended header: 扩展头是在帧体之前的可变宽度区域。这是为未来扩展定义的扩展点。对这个区域的处理取决于帧的类型。
* frame body: 帧体是一个可变宽度的字节序列，其格式取决于帧的类型。
#### 2.3.1 Frame Layout
下面的图表显示了所有帧类型的通用帧布局的细节。
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/c0a4af25-832f-41ef-9e79-d66065a45702)
* SIZE: 帧头的字节0到3包含帧大小。这是一个无符号的32位整数，必须包含帧头、扩展头和帧体的总帧大小。如果大小小于所需的帧头大小（8字节），则帧格式不正确。
* DOFF: 帧头的第4个字节是数据偏移量。它指示了帧内体的位置。数据偏移量的值是无符号8位整数，指定了4字节字数的计数。由于强制的8字节帧头，如果该值小于2，则帧格式不正确。
* TYPE: 帧头的第5个字节是类型码。类型码指示帧的格式和用途。根据帧的类型，帧头中的后续字节可能会有不同的解释。类型码为0x00表示该帧是一个AMQP帧。（类型码为0x01表示该帧是一个SASL帧，请参阅第5.3节SASL。）

#### 2.3.2 AMQP Frames
AMQP Frame的第6和第7个字节包含Channel number（请参阅第2.1节传输）。帧体被定义为一个performative，后跟一个不透明的有效负载。performative必须是第2.7节performative中定义的performative之一，并且被编码为AMQP类型系统中的描述类型。帧体中的其余字节形成该帧的有效负载。有效负载的存在和格式由给定performative的语义定义。
![image](https://github.com/zhan81776075/The-Journey-of-a-Software-Engineer/assets/39268323/50c58a8d-4568-41d3-a2be-178fbe9a9823)

一个没有主体的AMQP帧可以用于根据需要生成人工流量(artificial traffic)，以满足任何协商的空闲超时间隔(negotiated idle time-out interval)。请参阅连接的2.4.5空闲超时。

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
