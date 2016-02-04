##Articles
###InfoQ: 理解本真的REST架构风格
url: [here] (http://www.infoq.com/cn/articles/understanding-restful-style)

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