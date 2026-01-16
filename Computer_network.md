# 网络简介

**网络包括：**

- 网络边缘：主机、接入网络和物理媒介
- 网络核心：分组交换、互联网结构

**协议**：定义了网络实体之间发送和接收消息的格式、顺序以及消息传输和接收时所采取的操作。

## **接入网络连接方式**

- **数字用户线路（DSL）**
    - 早期家庭宽带主流技术
    - 使用频分复用：4khz以下低频段传输语音，以上高频段传输数字数据（上网数据）
- **基于有线电视（Cable）的宽带接入**
    - 顺序是是：ISP → 光纤 → CMTS → 共享同轴电缆入户 → 各用户的cable moderm → 电视或网络设备
    - 利用有线电视同轴电缆网低频传输电视信号，高频传输网络信号
    - 多个用户共享一段同轴电缆到CMTS
- **光纤到户(FTTH)**
    - 低衰减
    - 抗干扰
    - 超大带宽：几乎是无限的
    - 独享带宽：点到点连接，用户独享光纤容量

## **网络核心**

由大量互联的路由器（routers）组成的网状结构（mesh）

两种交换方式：

- **分组交换（Packet-switching）—— 互联网使用**
    - 主机（hosts）把应用层产生的长消息（如一个网页、一个文件）**拆分成多个较小的数据单元：packets（分组）**
    - 每个分组**独立地**在网络中传输
    - 在某一条链路上发送分组时，该分组会**独占这条链路的全部带宽**
    - 不预留资源，按需竞争，效率高
- **电路交换（Circuit-switching）—— 传统电话网使用**
    - 在通信开始前，**先建立一条端到端的专用电路**
    - 这条路径上的带宽在整个通话期间**被固定占用**
    - 先预留资源，全程独占，稳定但浪费
    - 早期在设计互联网时曾被考虑过**，**但**最终被分组交换取代**，因为
        - 数据通信是突发式的，电路交换对计算机通信而言效率低
        - 在连接时分配的传输速率固定，而互联网连接需要的速率变化很大
        - 交换机/路由器为每一个活跃连接保存信息，导致开销巨大

## 时分复用和频分复用（电路交换）

- **频分复用（Frequency Division Multiplexing, FDM）**
    - 将总带宽（一条无线信道的可用频率范围）划分为多个较窄的频率子带（频段），每个用户或通信信道独占一个子带。
    - 每个用户只能以该窄带所能支持的最大速率进行通信。

- **时分复用（Time Division Multiplexing, TDM）**
    - 将时间划分为周期性的时隙（time slots），每个用户轮流在指定的时隙内使用整个信道带宽。
    - 每个用户只在分配给自己的时隙内发送数据。
    - 在自己的时隙中，可以以全信道速率发送（因为此时独占整个带宽）。

## 分组交换

- 数据被切分为“分组”（Packets）进行发送
- 每个分组由“头部（Header）” + “载荷（Payload）”组成
    - header：包含控制和路由所需的信息，用于指导网络设备如何处理这个分组
    - payload：真正要传输的用户数据的一部分
- 交换机/路由器根据header转发数据包
    - 存储转发（Store-and-Forward）
        - 完整接收整个以太网帧；
        - 检查帧是否有错误（如 CRC 校验）；
        - 决定是否转发。
    - 直通式交换（Cut-through switch）
        - 一旦读取到帧头中的目的 MAC 地址（通常前 6–14 字节），就立即开始转发；
        - 不等待整个帧收完，也不做 CRC 错误校验（或仅在部分实现中做有限检查）。
- 使用**统计复用**（statistical multiplexing）的方式
    - 把总带宽灵活分配给当前有数据要发的用户，而不是平均或固定分配。
    - 临时的超载使用buffer承载，持续的超载会导致丢包
- 可以使用每个用户活跃的概率和**二项式分布**来预测带宽支持的最大用户数量

## 互联网结构

- 互联网是一个“网络的网络”，由全球成千上万个独立运营、形态各异的网络，通过协议和技术相互连接而构成的集合体。

  - 由骨干网(tier1 ISP)、区域性ISP、接入ISP和内容提供网络构成（如Google）

  - 内容提供网络往往会绕过主干和区域ISP，直接将自己的数据中心介入到互联网

<img src="./Assets/Computer_network_assets/internet_structure.png" alt="internet_structure" style="zoom:50%;" />

## 性能指标

<u>延迟</u>、<u>丢包</u>和<u>吞吐量</u>

- 节点延迟
  - d<sub>节点</sub> = d<sub>处理</sub> + d<sub>排队</sub> +d<sub>发送</sub> + d<sub>传播</sub> 
  - 处理延迟一般在毫秒内，用于位校验和确认发送的连接
  - 发送延迟取决于发送的速度和包长度
  - 传播延迟取决于物理连接的长度和传播速度
- 丢包：buffer已满时，到达的包会被丢弃
- 吞吐量：传输速率

# 网络层级结构

## OSI与TCP/IP四层模型

主要有两种经典模型：**OSI七层模型**（理论标准）和**TCP/IP四层模型**（事实标准）

<img src="./Assets/Computer_network_assets/OSI_model.png" alt="OSI_model"  />

在四层标准里，网络协议栈被分为：

- 应用层：HTTP, SMTP, FTP...
- 运输层：TCP, UDP
- 网络层：IP, 路由协议
- 网络接口层/链路层（有时被分开为链路层和物理层）：以太网、802.3等
- 物理层：和链路层分开时指物理媒介，光纤、电缆和空气，包括与信道密切相关的技术和指标的标准，例如蓝牙、NFC

## 层级关系

- **每一层的特性：**

  - **依赖下层**：每一层的功能实现都依赖于其直接下一层提供的服务

  - **服务上层**：每一层的存在目的是为其直接上层提供支持和服务

  - **相互独立**：各层之间保持独立性，层内变化不影响其他层


- **层内实现的灵活性：**

  - **多版本共存**：在同一层级内，可以存在多种不同的协议实现

  - **接口差异**：不同实现的接口可能略有差异

  - **协议选择权**：上层组件可以根据需要选择使用哪种下层协议


- **网络层的特殊性：**

  - **唯一统一**：在整个体系结构中，**IP层是唯一的、统一的协议层**

  - **核心枢纽**：IP层作为整个架构的核心枢纽，为上层提供统一的网络寻址和路由服务

  - **跨平台基础**：正是由于IP层的统一性，才实现了不同网络设备和系统的互联互通


## 主机和路由器的层级实现

主机需要实现所有的层级，路由器只负责网络层及以下的层级

## 互联网四层模型图示

<img src="./Assets/Computer_network_assets/Internet_Layered_Architecture.png" alt="Internet_Layered_Architecture" width="75%;" />

逻辑上，互联网采用**端到端原则（End-to-End Principle）**，同级之间进行通信。

<img src="./Assets/Computer_network_assets/Logic_Communication.png" alt="Logic_Communication" width="75%;" />

> 应用层和传输层是**逻辑端到端通信**，实际的数据传输必须**逐层向下、逐跳转发、再逐层向上**。

数据流实际走向：

<img src="./Assets/Computer_network_assets/Physical_Communication.png" alt="Physical_Communication" width="75%;" />

## 模型优势和问题

Pros: 如果没有层级结构，不同的网络协议需要根据彼此开发多种协议。而中间层为它们提供了一个共同的抽象接口。同时也方便增加新的层级。

Cons: 可能导致性能问题；头文件相当大；有些层级需要重复实现低层的功能；对于特定情况，需要跨越层级。
	NAT需要重新映射IP地址，防火墙需要检查数据包

# 应用层

## 网络应用模型

- **客户端服务器模型**
  - 服务器
    - 永远在线
    - 固定IP地址
    - 部署在数据中心、便于扩展
  - 客户端
    - 主动发起连接
    - 间歇性连接
    - 动态IP地址
    - 不直接互相通信
- **P2P**
  - 没有中心服务器：所有节点地位平等
  - 节点直接通信：每个节点既是客户端又是服务器
  - 双向服务交换：既请求数据，又交换分发数据

## 网络进程

进程（processes)是网络通信的真正执行者。

在同一台主机内，进程由操作系统定义的机制（如共享内存、消息队列、管道）通信

不同主机的进程通过网络通信交换信息，其中：

- 客户端进程发起通信
- 服务器进程等待连接

P2P应用内既存在客户端进程又存在服务器进程

## 套接字（socket)

进程通过套接字执行收发信息的操作，类比于网络通信的门。一次网络通信需要发送和接收方的两扇门来完成

套接字（Socket）既是**抽象概念**，也是**具体实现中的实体**，同时**通过API接口暴露给程序使用**

- 在操作系统中，套接字是**内核对象/资源**，它占用资源，可被调度
  - 在Linux中，套接字创建时：
    - 内核分配 `struct socket` 等数据结构
    - 与文件系统关联（Unix一切皆文件，socket也有文件描述符）
    - 占用内核内存，包含缓冲区、协议控制块（如TCP的 `tcp_sock`）
- 对应用程序而言，套接字表现为**一组API函数**：
  - `socket()`、`bind()`、`connect()`、`send()`、`recv()`、`close()`
  - 这些API操作内核中的套接字实体，返回**文件描述符**作为句柄
  - 从编程视角，套接字API是**网络I/O的抽象接口**，隐藏底层协议细节

## 通信寻址

- IP地址：主机标识
- 端口号：进程标识
  - 1-1023之间的端口号被称为**知名端口**，通常需要系统权限才能监听，对应着通用的网络服务。
  - http服务器一般在80端口，https服务器一般在443端口，邮件服务器一般在25端口
- 所以需要一个**组合标识**进行通信：`IP地址 : 端口号`

## 应用层协议

- 一个完整的应用层协议主要定义以下四个方面的内容：
  - 消息类型：请求、回应...
  - 消息语法：消息的具体格式和结构
  - 消息语意：消息中每个字段的含义
  - 交互规则：何时及如何发送/响应消息
- 协议分为公开协议和专有协议
  - 公开协议：由 **IETF** 等组织在 **RFC** 文档中定义，任何开发者都可据此开发能互相通信的软件（**HTTP(S), SMTP, FTP, WebRTC**）
  - 私有协议：由公司或组织内部定义和控制，便于快速迭代、优化和保障服务特色（**Skype, Zoom, Microsoft Teams**）

## URL

称为统一资源定位符（Uniform Resource Locator），示例和解析如下：

```protocol://host-name[:port]/directory-path/resource```

- protocol: http, ftp, https, smtp etc.
- hostname: DNS name, IP address
- port: defaults to protocol’s standard port(e.g., http: 80 https: 443)
- directory path: hierarchical, reflecting file system
- resource: Identifies the desired resource

## HTTP

### 定义

HTTP 是超文本传输协议，即**H**yperText **T**ransfer **P**rotocol

### 特点

- HTTP使用TCP协议连接

- HTTP是无状态的，服务器不会维护客户端过去的连接信息
- HTTP头部在1.0和1.1是ASCII纯文本格式，在Http/2之后改为二进制并搭配HPACK压缩算法
-  在所有http版本中，body支持多种格式，通过header的 `Content-Type` 字段来告知接收方消息体的格式

### HTTP信息格式

**请求信息**

- 第一行是请求行，包含：方式 / URL / 协议版本
- 之后是header行，每行都是“字段名：字段值”的组合
- 随后是body

```HTTP
POST /api/login HTTP/1.1
Host: example.com
Connection: keep-alive
Content-Type: application/json
Content-Length: 56
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Accept: application/json, text/plain, */*
Accept-Encoding: gzip, deflate, br
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9

{"username": "john_doe", "password": "secret123"}
```



**回应信息**

- 第一行是状态行，包含：协议版本 / 状态码 / 状态短语
- 之后是header行，同样是“字段名：字段值”的组合
- 随后是请求的data

```http
HTTP/1.1 200 OK
Date: Mon, 27 Jan 2025 14:30:45 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 89
Connection: keep-alive
Server: nginx/1.18.0
Cache-Control: max-age=3600, public
ETag: "abc123xyz"
X-Request-ID: req_7890123456
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1643299200

{
  "status": "success",
  "data": {
    "id": 123,
    "name": "张三",
    "email": "zhangsan@example.com"
  },
  "timestamp": "2025-01-27T14:30:45Z"
}
```

### HTTP请求method

HTTP/1.1规范定义了9个标准方法，以下是常见的几种

**GET**

从服务器获取资源（如数据、文件），不修改服务器状态，属于“安全”且“幂等”方法（多次请求结果一致）。常用于查询或读取数据。

- 是默认方法（若不指定 method），是安全且幂等的
- 不带请求体（body）
- 数据通常通过 URL 查询参数传递
- 场景：获取用户列表、文章内容或搜索结果（如 ?query=term）

**HEAD**

与GET几乎完全相同，但**服务器只返回响应头，不返回响应体**

- 用途是检查资源是否存在，获取资源元数据，检查是否更新（缓存验证）

**POST**

向服务器提交数据，通常用于创建新资源或触发服务器端操作。非幂等（多次请求可能创建多个资源）。

- 常触发服务器端处理（如存储数据）。
- 需要 body 携带数据（如 JSON、表单）
- 需设置 Content-Type 头（如 "application/json"）
- 场景：注册用户、提交表单、上传文件。

**PUT**

更新服务器上的现有资源，或在指定 URI 创建资源（若不存在）。幂等（多次请求结果相同）。

- 覆盖性更新（替换整个资源）。
- 需要 body 提供更新数据。
- 通常指定资源 ID（如 /users/123）。
- 场景：更新用户资料、修改文章内容。

**DELETE**

删除服务器上的指定资源。幂等（多次删除同一资源，结果一致）。

- 返回状态码（如 204 表示无内容）。
- 通常不带 body（但某些 API 支持）。
- 指定资源 URI（如 /users/123）。
- 场景：删除用户账户、移除订单。

### HTTP响应的状态码

![HTTP_status_code](./Assets/Computer_network_assets/HTTP_status_code.png)

常见的有：

- **200 OK**：最常见的成功状态码，表示一切正常
- 201 Created：请求成功，并且服务器创建了一个新资源
- 204 No Content：请求成功处理，但响应体为空（不返回任何数据）
- 301 Moved Permanently：请求对象被移动到新的位置，新位置信息会在Location字段给出
- 302 Found：请求的资源临时位于另一个 URI，客户端应暂时使用新地址
  - 用户未登录时访问后台，重定向到 `/login`

- **304 Not Modified**：服务器资源没有发生变化，告诉客户端可以使用本地的缓存版本
- 401 Unauthorized：请求需要用户身份认证
- **403 Forbidden**：服务器理解请求，但拒绝执行，因为客户端没有足够的权限
- 404 Not Found：资源未找到
- **451 Unavailable For Legal Reasons**：请求的内容（网页、视频或文件）存在，但服务器因为接到了法律禁令、政府查封或版权诉讼，不得不禁止用户访问
- 500 Internal Server Error：服务器在处理请求时遇到了无法处理的错误
- **502 Bad Gateway**：作为网关或代理的服务器，从上游服务器（如应用服务器）收到了无效响应
  - 代理层的问题，不是客户端错，也不是最终服务逻辑错

- 503 Service Unavailable：服务器暂时无法处理请求
  - 服务器正在重启
  - 数据库连接池耗尽
  - 自动扩缩容前的短暂过载


### Cookie

由于HTTP协议是没有状态的，Cookie被使用于维持一定的状态。

Cookie 本身通常只存储一个唯一的、无意义的标识符（ID）。 这个 ID 本身不包含你的用户名、购物车内容等敏感数据。

- 设定Cookie

  - 通过HTTP 响应消息中的 `Set-Cookie` 头行，服务器向用户“颁发”Cookie

    ```http
    HTTP/1.1 200 OK
    Set-Cookie: sessionid=38afes7a8; Path=/; HttpOnly
    ```

    这行代码告诉浏览器：“请创建一个 Cookie，名称为 `sessionid`，值是 `38afes7a8`，以后访问本站点 (`Path=/`) 时要记得发回给我。”

- 使用Cookie

  - 在收到并保存了 Cookie 之后，浏览器此后向**同一域名**发起的每一个 HTTP 请求中，都会***自动携带**这个头部。

    ```http
    GET /cart HTTP/1.1
    Host: www.example.com
    Cookie: sessionid=38afes7a8
    ```

    这行代码告诉服务器：“我是之前那个 `sessionid` 为 `38afes7a8` 的用户。” 服务器看到这个，就能“认出”你。


-  Cookie 文件储存于用户的电脑上（由浏览器管理），它本质上是一个小型数据库，按照域名来存储键值对（Cookie 名称和值），以及相关的属性（如过期时间、安全设置等）。
- 服务器通过请求中的 `Cookie` 头拿到 ID（如 `sessionid=38afes7a8`）后，它会用这个 ID 作为“钥匙”，去自己的**后端数据库**里查找匹配的记录。这条记录里才存放着与该会话相关的所有信息，如你的用户ID、登录状态、购物车商品列表、偏好设置等。
- 清除Cookie最常见的是主动过期，有绝对时间、相对时间和会话结束后过期，也可以通过服务器的指令删除，用户也可也以手动清除。

## HTTP版本

<img src="./Assets/Computer_network_assets/HTTP_structure.png" alt="HTTP_structure" width="75%;" />

- **First HTTP implementation** (1990) - Tim Berners-Lee at CERN

- **HTTP/0.9** (1991) - Simple GET command for the Web

**HTTP/1.0** - 1992 

- 非持续连接：一个TCP请求下载一个资源
  - 需要显式添加`Connection: keep-alive`来启用持续连接

**HTTP/1.1** – 1996

- 持续性连接：默认启用持续连接，（除非显式指定`Connection: close`）
  - 有超时机制：通过`Keep-Alive: timeout=5, max=100`头部控制

- 流水线机制：持续连接的高级特性，允许客户端在等待上一个响应到达之前就发送下一个请求，显著减少网络延迟
  - 必须启用持续连接
  - 服务器**必须按照请求到达的顺序**返回响应（大文件存在队头阻塞问题）
  - 所有主流浏览器都**默认禁用**
- 默认明文传输，没有TLS加密

**HTTP2.0** - 2015

HTTP/2 是对 HTTP/1.1 的一次**协议层重构**，目标是解决高延迟、低并发效率的问题，而不是改变 HTTP 的语义

- 二进制分帧（Binary Framing）

  - HTTP/2：将请求/响应拆成**二进制帧（Frame）**
  - 帧组成**流（Stream）**，流在同一连接内并发传输
- 多路复用（Multiplexing）
  - 多个请求/响应并行在一条 TCP 连接中交错传输，不再需要按顺序返回响应
  - 每个http请求有自己的Stream ID区分，接收端可以根据 Stream ID 有序组装成 HTTP 消息
  - 解决头部阻塞问题（但TCP仍然是按顺序发送，所以运输层仍存在阻塞问题）
- 头部压缩
  - HPACK 算法：在客户端和服务器同时维护一张头信息表，所有字段都会存入这个表，生成一个索引号，重复的 Header 只传索
- 服务器推送：服务器可以主动向客户端发送信息
- TLS支持：规范中有两种模式，其中h2（HTTP/2 over TLS）是浏览器唯一支持的http2模式

**HTTP3.0** - 2022

下层协议由TCP变为UDP，其QUIC协议基于UDP实现

- 无队头阻塞（QUIC协议）
  - QUIC是一个在UDP上的伪TCP + TLS +HTTP/2的多路复用协议
  - QUIC 协议也有类似 HTTP/2 Stream 与多路复用的概念，当某个流发生丢包时，只会阻塞这个流，其他流不会受到影响，因此不存在队头阻塞问题
- 更快的连接建立
  - 对于 HTTP/1 和 HTTP/2 协议，TCP 和 TLS 是分层的，需要分批次来握手，先 TCP 握手，再 TLS 握手
  - HTTP/3 的 QUIC 协议并不是与 TLS 分层，而是 QUIC 内部包含了 TLS，仅需 1 个 RTT 就可以「同时」完成建立连接与密钥协商
- 连接迁移
  - Http3使用连接ID标记通信的两个端点（不再依赖源地址、目标地址、源端口·、目标端口四元组），即使连接网络发生变化（如4G切换到Wi-Fi），导致IP地址发生变化，仍可以无缝使用原连接，消除重连成本和卡顿感

**HTTPS**

这时目前浏览器地址栏最常看到的开头，代表HTTP + TLS

- Http2不强制使用TLS
- 但现实应用中，http2和https基本绑定
- 主流浏览器（如 Chrome、Firefox）已对非 HTTPS 网站标记为“不安全”，并逐步限制某些功能（如地理位置、Service Worker 等）仅在 HTTPS 下可用

**主流版本HTTP版本**（2026年1月）

- HTTP/2 是当前事实上的主流
- HTTP/1.1 仍然大量存在（兼容与兜底）
- HTTP/3 正在快速增长，但尚未成为“默认主流”

## HTTP缓存技术

### 强制缓存

- 在缓存未过期时不发请求，直接用本地缓存
- 强缓存失效后发请求，但可能返回 304（不传 body）

利用两个 HTTP 响应头部：

- `Cache-Control`， 是一个相对时间，优先级更高

  ```json
  Cache-Control: public, max-age=31536000, immutable
  ```

  - public：响应可以被任何中间代理和客户端缓存
  - private：响应只能被最终用户客户端（浏览器）缓存
  - no-cache：可以缓存但每次使用前必须向源服务器验证
  - no-store：完全不缓存任何内容
  - max-age：从请求时间开始缓存可重用的最长时间（秒）
- `Expires`，是一个绝对时间

  ```json
  Expires: Wed, 21 Oct 2026 07:28:00 GMT
  Expires: 0 // 强制过期
  Expires: -1 //已过期
  ```

### 协商缓存

配合强制缓存使用，当未能命中强制缓存的时候，才发起协商缓存字段请求

- 两种机制
  - 使用`If-Modified-Since`和`Last-Modified`实现
  - 使用`If-None-Match`和`ETag`实现，`Etag`优先级高于`Last-Modified`


### CDN

通过分布式节点就近向用户提供内容的网络架构，目的是提升访问速度、稳定性，并降低源站压力

- 将网站或应用的静态资源（图片、视频、JS/CSS、安装包等）缓存到全球或区域各地的边缘节点
- 用户访问时，优先从距离最近、网络状况最优的节点获取内容，而不是直接访问源服务器

``````
// 通过CDN访问视频资源

资源URL（http://netcinema.com/6Y7B23V）→ 本地DNS服务器进行查询 → netcinema.com的权威DNS服务器返回CNAME → 
本地服务器再次查询CNAME提供的域名 → CDN的权威DNS服务器“就近”返回IP → 浏览器使用该IP请求资源
``````

## SMTP

> simple mail transfer protocol

- SMTP是用于发送电子邮件的**应用层**协议
- 依赖的传输层协议是TCP
- 负责邮件的发送和中转
- 使用文本命令进行交互

**发送邮件流程**

发送方UA（user agent）→  发送方服务器 → 接收方服务器 → 和接收方UA

**接收邮件协议**

- SMTP不负责接收邮件，由以下两种协议负责

  | POP3 | 下载并删除邮件（通常）   | 客户端 ← 服务器 | 110 / 995 |
  | ---- | ------------------------ | --------------- | --------- |
  | IMAP | 同步邮件（保留在服务器） | 客户端 ↔ 服务器 | 143 / 993 |

## DNS

Domain Name System，域名系统

核心作用：将域名解析为 IP 地址（正向解析），或将 IP 地址反查为域名（反向解析）

DNS是一个：

- 分布式数据库
  - 高可用性（避免单点故障瘫痪所有网络服务）
  - 负载分散
  - 本地化管理（每个组织管理自己的域名）
- 分层结构的系统（hierarchical）
- 应用层协议（运行在TCP/UDP上，默认使用UDP端口53）



从输入一个URL`cs.umass.edu`开始，DNS的工作步骤

1. 本地缓存检查：操作系统或浏览器先查本地是否已有该域名的 IP。
2. 查询本地 DNS 服务器（如 ISP 提供的 DNS，或 8.8.8.8）。
3. 如果本地 DNS 服务器不知道，它会向 根域名服务器（Root Server） 查询。
4. 根服务器返回 `.edu` 顶级域（TLD）服务器的地址。
5. 本地 DNS 向 `.edu` TLD 服务器查询 `umass.edu` 的权威服务器。
6. TLD 返回 `umass.edu` 的权威 DNS 服务器地址。
7. 本地 DNS 向 `umass.edu` 的权威服务器查询 `cs.umass.edu` 的 IP。
8. 权威服务器返回 IP（如 `128.119.245.12`）。
9. 本地 DNS 缓存结果，并返回给你的计算机。
10. 浏览器用该 IP 建立连接，加载网页。

- 这个过程称为递归查询 + 迭代查询的组合
- 主机到本地DNS服务器是递归查询，本地服务器与其他层级之间采用迭代查询
- 本地DNS服务器
  - 不严格属于DNS层级
  - 每个ISP都会有一个，也称为默认DNS服务器
  - 设备通过主机配置协议（例如 DHCP）了解到本地 DNS 服务器的地址
  - 缓存已经查询的结果，如果没有记录就作为代理向DNS层级结构查询



### DNS层级结构

- 根服务器
  - DNS查询的起点
  - 管理`.` ，域名`www.baidu.com`实际上是`www.baidu.com.`
  - 告诉查询者：要找的顶级域（如.com、.cn、.org），对应的顶级域服务器在哪里
  - 全球 13 组（和数百个镜像）
- 顶级域服务器（TLD）
  - 管理`.cn`（中国）、`.us`（美国）、`.uk`（英国）`.com`、`.org`、`.net`、`.info` 等
  - 告诉查询者：要找的二级域名（如[baidu.com](https://baidu.com/)、[qq.com](https://qq.com/)），对应的权威 DNS 服务器在哪里
- 权威DNS服务器
  - 管理具体的二级域名及其下的所有子域名，是域名的最终管理者，域名的所有者配置
  - 具体机构维护自己的子域名，如`www.baidu.com`、`tieba.baidu.com`、`image.baidu.com`等所有子域名
  - 返回查询者最终的IP地址

### 查询方式

**递归查询**：客户端（或发起查询的DNS服务器）要求被查询的DNS服务器**必须返回最终答案**或错误信息。

```
客户端 --> 本地DNS服务器（递归查询）
       "请给我 www.example.com 的IP地址，一定要给我最终答案！"
       
本地DNS服务器 --> 根服务器 --> .com服务器 --> 权威服务器
        （本地DNS服务器自己完成所有后续查询，直到拿到最终答案）
        
本地DNS服务器 --> 客户端
        "这是 www.example.com 的IP地址：x.x.x.x"```
```

**迭代查询**：查询者只要求被查询的服务器提供**它知道的最佳信息**，可能是最终答案，也可能是**指向更接近目标的服务器**。

``````
1. 你的电脑（递归）→ 本地DNS服务器
   "给我 www.example.com 的IP地址（一定要最终答案）"

2. 本地DNS服务器（迭代）→ 根服务器
   "www.example.com 的IP？" → "问 .com 服务器（地址是...）"

3. 本地DNS服务器（迭代）→ .com 服务器
   "www.example.com 的IP？" → "问 example.com 权威服务器（地址是...）"

4. 本地DNS服务器（迭代）→ example.com 权威服务器
   "www.example.com 的IP？" → "IP是 x.x.x.x"

5. 本地DNS服务器 → 你的电脑
   "www.example.com 的IP是 x.x.x.x"
``````



### DNS记录类型

distributed database storing resource records (RR)

基本格式：RR format: (name, value, type, ttl)

TTL是：time to live存活时间。本地 DNS 服务器或用户设备缓存中可以保留的最长时间。

- ### **A记录（Address Record）**

  - 最基本的记录，将**主机名映射到IPv4地址**
  - name：域名
  - value：IP address

- ### **NS记录（Name Server Record）**

  - 域名服务器记录，指定域名的权威DNS服务器
  - name：域名区域
  - value：权威服务器的主机名

- ### **CNAME记录（Canonical Name Record）**

  - 别名记录，让一个域名指向另一个域名
  - name：别名域名
  - value：目标域名，须以`.`结尾，和对应的A/AAAA记录

- ### **MX记录（Mail Exchange Record）**

  - 指定域名的邮件服务器
  - name：需要接收邮件的域名
  - value：邮件服务器主机名（优先级数值` + `邮件服务器域名），需要对应的A记录

>  **CDN配置**：当你使用CDN时，通常需要将你的域名（如 `www.example.com`）通过 **CNAME** 记录指向CDN提供商给你的地址（如 `example.cdnprovider.com`）。而CDN提供商为了管理这些CNAME记录，会要求你将自己域名的**NS记录**指向他们的域名服务器（即更改域名解析服务器），以便他们能完全控制你域名的解析过程，实现灵活的流量调度和故障转移。这就是“DNS托管”或“更改Nameserver”。

# 运输层

运输层程序一般运行在系统内核

## 多路复用/分解

一台主机上可能同时运行多个应用程序（进程），每个应用程序都可能通过网络发送或接收数据。而主机只有一个 IP 地址，但需要区分不同应用的数据。这就需要传输层的多路复用与多路分解机制。

- **多路复用（Multiplexing）**：发生在**发送方**，将来自多个套接字（sockets）的数据收集起来，封装成传输层段（segment），并添加传输层头部（如源端口、目的端口等），然后交给网络层发送。

- **多路分解（Demultiplexing）**：发生在**接收方**，根据传输层头部中的信息（主要是端口号），将收到的段正确地交付给对应的套接字（即对应的应用程序）。

- UDP：
  - 创建socket的时候需要给定**目标IP地址**，**目标端口号**
  - 接收方主机会检查数据包header的的目标端口并将其交给对应端口的程序
  - 对于IP/UDP，相同目标端口的数据包即使源IP不同，依然会被交给同一个socket
    - 因此，服务器端也是仅需一个固定socket，不管有多少连接
    - 客户端一个UDP仅需一个socket

- TCP：
  - TCP使用四元组（**源 IP 地址、源端口号、目的 IP 地址、目的端口号**）来唯一标识连接

  - 服务器端会首先创建一个socket绑定80/443端口，用于监听连接

  - 之后每一个连接请求创建一个新的socket，数据包的通过四元组标识交给对应socket

    - 于是，服务器端对每个连接请求创建一个对应socket连接
    - 客户端一个TCP需要一个socket
    - 服务器端一共有“TCP连接数 + 1”个socket

    > 在操作系统的网络栈中，一个已建立的 TCP 连接，必然对应一个已连接 Socket

## UDP

- 无连接（没有握手，速度更快），不可靠，无序的传输方式
- 无冗余拓展的“尽力而为”型IP协议
- 没有拥塞控制



**应用场景**

- 流媒体应用
  - 速率敏感，看重延迟；对丢包容忍度高
  - Zoom，Twitch直播...
- DNS：
  - 查询/响应类模型，一般只需一次往返，且载荷小（通常<512 字节）
  - 避免“握手”的时间开销，加快解析速度
  - 在请求量大时可回退为TCP，但默认UDP
- SNMP
  - 对可靠性要求不高，但是要求低开销
- HTTP/3
  - 运行在UDP上，具体是基于QUIC（Quick UDP Internet Connections）上
  - QUIC在应用层实现了可靠性，拥塞控制，加密和多路复用等功能



**报文格式**

- 仅包含8字节（Byte）头部，和长度可变的payload
- 以32位（bit）的长度对齐

![UDP_segment_header](./Assets/Computer_network_assets/UDP_segment_format.png)

**校验和**

- Checksum（校验和）的主要目标是**检测传输过程中可能发生的错误**，比如比特翻转、数据丢失、乱序等
- 仅提供信息，告诉接收方"数据可能出问题了"。**不纠正错误**
- 不能检测到所有错误（如果恰好错误使得加和结果不变的话）
- 是可选的，如果Checksum字段全0表示不使用checksum
  - IPv6强制使用
- 需要一定性能开销，在一些高性能网络中checksum会被禁用



- 发送方：
  - 将UDP内容视为多个16位整形数，进行**二进制加法**
  - 若产生进位，则将进位加到结果末尾
  - 对加和结果进行二进制取反（1变0，0变1）
  - 取反后的结果就是Checksum，填入UDP头部的Checksum字段
- 接收方：
  - 将checksum字段临时置0后，执行和发送方一样的计算过程
  - 比较得出的结果和收到的checksum值是否一致
  - 如果不等，接收方丢弃此报文且不通知发送方



## 可靠传输协议

Reliable data transfer protocol (rdt) - 渐进式设计思路

- **RDT 1.0**：假设完美信道（不丢包、不损坏、不重排）
  - **概念意义**：建立理想基准，理解可靠传输的基本需求
- **RDT 2.0**：引入**比特差错**处理（但假设不会丢包）
  - **核心机制**：校验和、ACK/NAK确认
  - **关键思想**：**停等协议（Stop-and-Wait）**
    - 发送一个数据包后等待接收方的回应（没有超时，所以如果丢包会陷入永久等待）
  - 缺陷：ACK/NAK本身也可能出错
- **RDT2.1**：引入序号（Sequence Numbers）解决 ACK/NAK 损坏问题
  - 发送的每个包带有 **1-bit 序号（0 或 1）**，用来判断重复包和消除ACK/NAK错误
- **RDT2.2**：用带序号的ACK取代NAK
  - 接收方总是返回ACK，但ACK包含的是最后成功接收的包序号
- **RDT3.0**：引入**丢包**处理，信道不仅会出错还会丢包
  - 新增机制：**超时重传**
  - 性能很差因为停等机制，处理方式：
    - **滑动窗口（Sliding Window）**：调整发送/接收窗口大小，允许连续发送多个未确认数据包。若base包（最老的未确认包）超时，则充传所有窗口内的包
    - **选择重传（Selective Repeat）**：接收方缓存乱序到达的正确数据包，每个未确认包有单独定时器。发送方仅重传真正丢失或未确认的个别数据包

## TCP

- 可靠的，有序的传输方式
- 需要建立连接
- 具有拥塞控制
- 具有流量控制



**应用场景**

- HTTP
- FTP、SFTP/SCP
- SMTP（POP3/IMAP）
- SSH
- 关系型数据库（MySQL、PostgreSQL、Oracle）
- 物联网（IoT）与工业控制



### 报文格式

- 同样是以32位（bit）对齐（解释了为什么长度是4字节的整数倍）

<img src="./Assets/Computer_network_assets/TCP_segment_format.png" alt="TCP_segment_format" style="zoom:50%;" />

- **序列号**：RDT序列号机制的工业级增强实现
  - 在建立连接时由计算机生成的随机数作为其初始值
  - 客户端向服务端发起连接请求时，发送一个 SYN=1 的 TCP 报文段，表示 “同步序列号”。这个 SYN 包的 **序列号字段** 填写的就是客户端生成的随机初始序列号
  - 在初始序列号的基础上，按实际发送的字节数累加
- **确认应答号**：接收方期望收到的下一个序列号（类似于RDT2.2的思想）
- **首部长度**：TCP长度不固定，这个字段表示 TCP header的长度
  - 总长度必须是4字节的整数倍
  - 头部固定长度20字节（Byte)
  - 选项字段长度范围为 0~40 字节
- **保留位**：为未来协议扩展预留，须置为 0
- **标志位**（控制位）一共6位：
  - ACK
  - RST
  - SYN
  - FIN
