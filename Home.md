tomcat阅读指南：

 
包名                 |          用途    
--------------       |  -------------
javax                | servlet/jsp/el相关的api    
org.apache.catalina  | tomcat自身架构    
org.apache.coyote    | http、ajp协议实现相关的类    
org.apache.el        | 实现el规范    
org.apache.jasper    | 实现jsp规范、编译jsp文件    
org.apache.juli      | tomcat的日志系统    
org.apache.naming    | jndi实现    
org.apache.tomcat    | tomcat的工具包、net、digester xml解析器  

阅读顺序:

可以从org.apache.catalina.startup.Bootstrap这个类开始看起，

然后到org.apache.catalina.startup.Catalina,

在Catalina类中会触发conf/server.xml文件的解析，

这时要看org.apache.tomcat.util.digester中的类，

解析的过程中会用到org.apache.catalina.startup包中的很多RuleSet类，

server.xml文件解析完后，会生成org.apache.catalina.core包中的各种StandardXXX类的实例，

比如StandardServer、StandardService、StandardEngine等等，

这些Standard组件都是有生命周期的，接着会调用他们的init、start等方法，

会触发下面这些组件进入init、start状态

org.apache.catalina.connector.Connector

org.apache.coyote.http11.Http11Protocol

org.apache.tomcat.util.net.JIoEndpoint

在JIoEndpoint(或NioEndpoint、AprEndpoint)中会监听8080这样的端口，

有请求进来了，就进行相关的io操作，接着转到org.apache.coyote包中的相应类进行协议解析，

生成org.apache.catalina.connector.Request和org.apache.catalina.connector.Response实例，

然后转到各种Valve、应用Filter，最后到达应用的Servlet/JSP。

![](https://github.com/sqtds/tomcat7/blob/master/wiki/tomcat-arti.png)

