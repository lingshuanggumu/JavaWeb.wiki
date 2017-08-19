# web.xml加载过程
当我们去启动一个web项目时，容器(JBoos、Tomcat等)首先会读取项目web.xml配置文件里的配置，当这一步骤没有出错并且完成之后，项目才能正常地被启动起来。
* 启动web项目时，容器首先会从web.xml读取两个节点：
\<listener\>和\<context-param\>
* 紧接着，容器创建一个ServletContext(application)，整个web项目所有部分都将共享这个上下文。
* 容器以\<context-param\>的name作为键，value作为值，将其转化为键值对，存入ServletContext。
* 容器创建\<listener\>中的类实例，根据配置的class类路径\<listener-class\>来创建监听，在监听中会有contextInitialized(ServletContextEvent args)初始化方法，启动web应用时，系统调用Listener的在该方法获取context-param
* 接着，容器会读取\<filter\>，根据指定的类路径来实例化过滤器。
* 以上都是在WEB项目还没有完全启动起来的时候就已经完成了的工作。如果系统中有Servlet，则Servlet是在第一次发起请求的时候被实例化的，而且一般不会被容器销毁，它可以服务于多个用户的请求。所以，Servlet的初始化都要比上面提到的那几个要迟。

总的来说，web.xml的加载顺序是: \<context-param\>-\> \<listener\> -\> \<filter\> -\> \<servlet\>。其中，如果web.xml中出现了相同的元素，则按照在配置文件中出现的先后顺序来加载。
# web.xml标签详解
# 参考资料
[Web.xml详解](http://blog.csdn.net/believejava/article/details/43229361)