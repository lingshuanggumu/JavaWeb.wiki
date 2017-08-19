# SpringMVC框架
## SpringMVC是什么？
springmvc是Spring的一个模块，提供web层解决方案(就与MVC设计架构)
## springmvc的工作过程介绍
1. 用户发起request请求，请求至DispatcherServlet前端控制器。
2. DispatcherServlet前端控制器请求HandlerMapping处理器映射器查找Handler。DispatcherServlet: 前端控制器，相当于中央调度器，各个组件都和前端控制器进行交互，降低了各个组件之间的耦合度。
3. HandlerMapping处理器映射器，根据url及一些配置规则(xml配置、注解配置)查找Handler，将Handler返回给DispatcherServlet前端控制器。
4. DispatcherServlet前端控制器调用适配器执行Handler，有了适配器通过适配器去扩展对不同Handler执行方式(比如：原始servlet开发，注解开发)
5. 适配器执行Handler；Handler是后端控制器，可以当成模型。
6. Handler执行完后后返回ModelAndView。ModelAndView: SpringMVC的一个对象，对model和view进行封装。
7. 适配器将ModelAndView返回给DispatcherServlet前端控制器。
8. DispatcherServlet调用视图解析器进行视图解析，解析后生成view，视图解析器根据逻辑视图名解析出真正的视图。view：SpringMVC视图封装对象，提供了很多view，比如jsp、freemarker、pdf、execel.......。
9. ViewResolver视图解析器给前端控制器返回view。
10. DispatcherServlet调用view的渲染视图的方法，将模型数据填充到request域。
11. DispatcherServlet向用户响应结果(jsp页面、json数据......).

* DispatcherServlet：前端控制器，由SpringMVC提供。
* HandlerMapping：处理器映射器，由SpringMVC提供。
* HandlerAdapter：处理器适配器，由SpringMVC提供。
* Handler：处理器，需要程序员开发。
* ViewResolver：视图解析器，由SpringMVC提供。
* view：真正的视图页面，由程序员编写。
## 入门demo
* 引入需要的jar包
* 在web.xml中配置前端控制器(\<servlet\>和DispatcherServlet)  
  在\<servlet\> -> \<init-param\> -> \<param-value\>标签中配置classpath:springmvc.xml
* 在springmvc.xml中配置springmvc架构的三大组件(处理器映射器、处理器适配器、视图解析器)
   * 处理器映射器

     在springmvc.xml中进行配置：
     BeanNameUrlHandlerMapping：根据url( xxx.action ) 匹配Spring容器的name。
     找到对应的Bean（程序员编写的Handler）

      `<bean class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping" />`
   * 处理器适配器

     在springmvc.xml中配置：
 
     `<bean class="org.springframework.web.servlet.mvc.SimpleControllerHandlerAdapter" />`

     程序员编写Handler要根据所配置的适配器的要求编写。
     SimpleControllerHandlerAdapter适配器要求：通过supports方法知道Handler必须要实现哪个接口  
   * 编写Handler
   * 配置Handler
   
     在springmvc.xml中配置Handler，由Spring管理Handler。

     `<bean name="/itemList.action" class="lx.springmvc.first.ItemController">`
    * 配置视图解析器
      
      `<bean class="org.springframework.web.servlet.view.InternalResourceViewResovler" />`
# 参考资料
1. [JAVAWEB开发之SpringMVC详解(一)——SpringMVC的框架原理、架构简介、与mybatis整合和注解方式的使用](http://blog.csdn.net/u013087513/article/details/73290717)