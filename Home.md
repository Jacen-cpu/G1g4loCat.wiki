# DIY_Tomcat daily

## basic mode

简单来说就是客户端服务端的一个模型。通过Socket可以建立其两者之间的数据流。两者之间的数据传输格式必须遵守http协议的要求。

## Request

这里我们浏览器发来的request数据是变化的。它本质上是字节流数据。转换成字符串是符合http request规范的。但是直接在我们的主体中处理是不明智，如果后续有更改，将会造成disaster。所有对Request数据的处理得封装到Request类中。

## Response

同样的道理创建了Response对象封装服务器对发送数据的处理。

## Text

访问文件的功能，这里主要就是一个文件的读取可以用普通的InputStream，省事就用hutool。

## Catalina

这里主要是实现一些Tomcat的一些内部类。这里也是为了实现cat的一个可配置化的目的。xml是一种常用的数据传输格式。还是那句名言“All computer science can be solved by adding additional layer of indirection”。每个类之间的关系是一种双向关联的关系。这样达到了一层一层解析xml配置文件的目的。

## log

log4j

## ThreadPool

单线程处理变为多线程，把监听后的操作放入一个线程里。这样就无需等待第一个请求处理完就可以处理下一条了。

## MultipleApp

除了对根目录的文件访问，还可以增加app应用。把这些app都抽象到一个Context类里面，表示不同的文件夹。它有两个属性一个是它的绝对路径，另一个是它的一个抽象路径。

## Servlet Configure

Servlet全称为Java Server Applet。另一个概念就是Servlet容器，用来载入和管理这些具体的Servlet类。所以这里实质上进行了两层Abstraction。

来点名言：

> All problems in computer science can be solved by adding additional layer of indirection.

这里的设计相当于实现Servlet容器。