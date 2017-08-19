# web.xml加载过程
当我们去启动一个web项目时，容器(JBoos、Tomcat等)首先会读取项目web.xml配置文件里的配置，当这一步骤没有出错并且完成之后，项目才能正常地被启动起来。
* 启动web项目时，容器首先会从web.xml读取两个节点：
\<listener\>和\<context-param\>
* 紧接着，容器创建一个ServletContext(application)，整个web项目所有部分都将共享这个上下文。
* 容器以\<context-param\>的name作为键，value作为值，将其转化为键值对，存入ServletContext。
* 容器创建\<listener\>中的类实例，根据配置的class类路径\<listener-class\>来创建监听，在监听中会有contextInitialized(ServletContextEvent args)初始化方法，启动web应用时，系统调用Listener的在该方法获取context-param
* 接着，容器会读取\<filter\>，根据指定的类路径来实例化过滤器。
* 以上都是在WEB项目还没有完全启动起来的时候就已经完成了的工作。如果系统中有Servlet，则Servlet是在第一次发起请求的时候被实例化的，而且一般不会被容器销毁，它可以服务于多个用户的请求。所以，Servlet的初始化都要比上面提到的那几个要迟。

总的来说，web.xml的加载顺序是: context-param-> listener -> filter -> servlet。其中，如果web.xml中出现了相同的元素，则按照在配置文件中出现的先后顺序来加载。
# web.xml标签详解
* web-app

部署描述符的根元素是\<web-app\>
* display-name

\<display-name\>test-hwp-web-application\</display-name\>定义了web应用的名称，可以在http://localhost:8080/manager/html中显示
* distibutable

\<distributable\>可以使用distributable元素来告诉servlet/JSP容器，Web容器中部署的应用程序适合在分布式环境下运行。
* context-param

\<context-param\>元素含有一对参数名和参数值，用作应用的Servlet上下文初始化参数，参数名在整个Web应用中必须是惟一的，在web应用的整个生命周期中上下文初始化参数都存在，任意的Servlet和jsp都可以随时随地访问它。\<param-name\>子元素包含有参数名，而\<param-value\>子元素包含的是参数值。作为选择，可用\<description\>子元素来描述参数。
* session-config

\<session-config\> 用于设置容器的session参数.
* listener

\<listener\>为web应用程序定义监听器，监听器用来监听各种事件，比如：application和session事件，所有的监听器按照相同的方式定义，功能取决去它们各自实现的接口，常用的Web事件接口有如下几个：

ServletContextListener：用于监听Web应用的启动和关闭；

ServletContextAttributeListener：用于监听ServletContext范围（application）内属性的改变；

ServletRequestListener：用于监听用户的请求；

ServletRequestAttributeListener：用于监听ServletRequest范围（request）内属性的改变；

HttpSessionListener：用于监听用户session的开始和结束；

HttpSessionAttributeListener：用于监听HttpSession范围（session）内属性的改变。
* filter

Filter可认为是Servle的一种“加强版”，主要用于对用户请求request进行预处理，也可以对Response进行后处理，是个典型的处理链。使用Filter的完整流程是：Filter对用户请求进行预处理，接着将请求HttpServletRequest交给Servlet进行处理并生成响应，最后Filter再对服务器响应HttpServletResponse进行后处理。Filter与Servlet具有完全相同的生命周期，且Filter也可以通过<init-param>来配置初始化参数，获取Filter的初始化参数则使用FilterConfig的getInitParameter()。

换种说法，Servlet里有request和response两个对象，Filter能够在一个request到达Servlet之前预处理request，也可以在离开Servlet时处理response，Filter其实是一个Servlet链。以下是Filter的一些常见应用场合:

(1)认证Filter

(2)日志和审核Filter

(3)图片转换Filter

(4)数据压缩Filter

(5)密码Filter

(6)令牌Filter

(7)触发资源访问事件的Filter

(8)XSLT Filter

(9)媒体类型链Filter
* servlet

Servlet通常称为服务器端小程序，是运行在服务器端的程序，用于处理及响应客户的请求。Servlet是个特殊的java类，继承于HttpServlet。客户端通常只有GET和POST两种请求方式，Servlet为了响应则两种请求，必须重写doGet()和doPost()方法。大部分时候，Servlet对于所有的请求响应都是完全一样的，此时只需要重写service()方法即可响应客户端的所有请求。

* welcome-file-list

\<welcome-file-list\>包含一个子元素\<welcome-file\>，\<welcome-file\>用来指定首页文件名称。\<welcome-file-list\>元素可以包含一个或多个\<welcome-file\>子元素。如果在第一个\<welcome-file\>元素中没有找到指定的文件，Web容器就会尝试显示第二个，以此类推。
# 参考资料
[Web.xml详解](http://blog.csdn.net/believejava/article/details/43229361)