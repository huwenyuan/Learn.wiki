##Articles
###1. InfoQ: 理解本真的REST架构风格
作者 李锟 发布于 2013年8月26日， url: [here] (http://www.infoq.com/cn/articles/understanding-restful-style)

**Web的技术架构包括了四个基石：**
* URI
* HTTP
* HyperText（除了HTML外，也可以是带有超链接的XML或JSON）
* MIME

Roy Fielding的博士学位论文[Architectural Styles and the Design of Network-based Software Architectures] (http://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)

REST架构风格最重要的架构约束有6个：

* **客户-服务器（Client-Server）**
  通信只能由客户端单方面发起，表现为请求-响应的形式。
* **无状态（Stateless）**
  通信的会话状态（Session State）应该全部由客户端负责维护。
* **缓存（Cache）**
  响应内容可以在通信链的某处被缓存，以改善网络效率。
* **统一接口（Uniform Interface）**
  通信链的组件之间通过统一的接口相互通信，以提高交互的可见性。
* **分层系统（Layered System）**
  通过限制组件的行为（即，每个组件只能“看到”与其交互的紧邻层），将架构分解为若干等级的层。
* **按需代码（Code-On-Demand，可选）**
  支持通过下载并执行一些代码（例如Java Applet、Flash或JavaScript），对客户端的功能进行扩展。

要深入理解REST，需要理解REST的五个关键词：

* 资源（Resource）
* 资源的表述（Representation）
* 状态转移（State Transfer）
* 统一接口（Uniform Interface）
* 超文本驱动（Hypertext Driven）

**HTTP/1.1协议**定义了一个操作资源的统一接口，主要包括以下内容：

* 7个HTTP方法：GET/POST/PUT/DELETE/PATCH/HEAD/OPTIONS
* HTTP头信息（可自定义）
* HTTP响应状态代码（可自定义）
* 一套标准的内容协商机制
* 一套标准的缓存机制
* 一套标准的客户端身份认证机制

从架构风格的抽象高度来看，常见的分布式应用架构风格有三种：

* 分布式对象（Distributed Objects，简称DO）

  架构实例有CORBA/RMI/EJB/DCOM/.NET Remoting等等
* 远程过程调用（Remote Procedure Call，简称RPC）

  架构实例有SOAP/XML-RPC/Hessian/Flash AMF/DWR等等
* 表述性状态转移（Representational State Transfer，简称REST）

  架构实例有HTTP/WebDAV

REST风格的架构所具有的6个的**主要特征**：
* 面向资源（Resource Oriented）
* 可寻址（Addressability）
* 连通性（Connectedness）
* 无状态（Statelessness）
* 统一接口（Uniform Interface）
* 超文本驱动（Hypertext Driven）

-------------

###2. Roy Fielding谈Google SPDY协议
作者 李锟 发布于 2012年7月2日, url: [here] (http://www.infoq.com/cn/news/2012/07/roy-on-google-spdy)

**Google SPDY协议：强制使用SSL**

REST要满足的一个非常重要的架构约束就是**“分层系统”（Layered System）**。HTTP/1.1协议为何如此设计，背后的指导原理正是REST。HTTP/1.1协议有一个很重要的目标就是支持分层系统的架构设计（常见的分层系统例如分层的缓存、分层的代理服务器、分层的防火墙等等）。分层系统要求整个系统实现**统一接口，保持HTTP消息的语义对于中间组件具有可见性**。

而SPDY协议因为强制使用SSL，**只支持端到端（User Agent到Origin Server）的密钥协商和通信**，将参与到HTTP通信链路之中的其他中间组件（缓存、代理服务器、防火墙等等）完全排除，因此无法满足“分层系统”的架构约束。

Http协议工作组：https://httpwg.github.io/

-----------

###3. 虚拟研讨会：如何设计好的RESTful API？
作者 马国耀 发布于 2013年7月26日, url: [here] (http://www.infoq.com/cn/articles/how-to-design-a-good-restful-api)

对客户端做身份认证，有几种常见的做法：

1. 在请求中加签名参数
2. 使用标准的HTTP身份认证机制
3. 使用OAuth协议做身份认证

REST开发框架：
* Java：
  * 支持JAX-RS规范的Jersey、RESTEasy、Restlet、Apache CXF
  * 不支持JAX-RS规范的Spring MVC等等
* Scala：
  * Spray