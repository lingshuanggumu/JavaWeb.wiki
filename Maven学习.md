# Maven的作用
Maven主要做了两件事：
* 统一开发规范与工具
* 统一管理Jar包

pom.xml文件是maven的核心配置文件，pom称为Project Object Model(项目对象模型)，用于描述整个Maven项目。
# pom.xml文件格式
* 1.modelVersion
当前Maven模型的版本号，对于Maven2和Maven3来说，它只能是4.0.0
* 2.groupId
顾名思义，这个应该是公司名或是组织名。一般来说groupId是由三个部分组成，每个部分之间以"."分隔，第一部分是项目用途，比如用于商业的就是"com"，用于非营利性组织的就　　是"org"；第二部分是公司名，比如"tengxun"、"baidu"、"alibaba"；第三部分是你的项目名
* 3.artifactId
Maven构建的项目名，比如你的项目中有子项目，就可以使用"项目名-子项目名"的命名方式
* 4.version
版本号，SNAPSHOT意为快照，说明该项目还在开发中，是不稳定的版本。在Maven中很重要的一点是，groupId、artifactId、version三个元素生成了一个Maven项目的基本坐标，这非常重要。

在上面的这些元素之外，还有一些元素，同样罗列一下：
* 1.packing
项目打包的类型，可以使用jar,war,rar,ear,pom，默认是jar
* 2.dependencies和dependency
Maven的一个重要作用就是统一管理jar包，为了一个项目可以build或运行，项目中不可避免的，会依赖很多其他的jar包，在Maven中，这些依赖就被称为dependency。
说到这里，就有一个本地仓库和远程仓库的概念了。官方下载的本地仓库的配置在"%MAVEN_HOME%\conf\settings.xml"里面，找一下"localRepository"就可以了；MyEclipse默认的本地仓库的地址在"{user.home}/.m2/repository"路径下，同样找一下"localRepository"就可以找到MyEclipse默认的本地仓库了。
本地仓库和远程仓库是这样的，Maven工程首先会从本地仓库中获取jar包，当无法获取指定jar包时，本地仓库会从远程仓库（中央仓库）中下载jar包，并放入本地仓库以备将来使用。
* 3.properties
properties是用来定义一些配置属性的，例如project.build.sourceEncoding（项目构建源码编码方式），可以设置为UTF-8，防止中文乱码，也可定义相关构建版本号，便于日后统一升级。
* 4.build
build表示与构建相关的配置，比如build下有finalName，表示的就是最终构建之后的名称。
## Maven的目录结构：
* main目录下是项目的主要代码，test目录下存放测试相关的代码
* 编译输出后的代码会放在target目录下
* src/main/java下存放Java代码，src/main/resources下存放配置文件
* Web项目会有webapp目录，webapp下存放Web应用相关代码
* pom.xml是Maven项目的配置文件

# Maven Build Goal
选择Maven Build，第一次运行会出现Run Configurations对话框，主要是在Goals框中输入要编译出的目标文件，Goals的选项包括：
* validate 
* initialize 
* generate-sources 
* process-sources 
* generate-resources 
* process-resources
* compile compile 
* process-classes 
* generate-test-sources 
* process-test-sources 
* generate-test-resources 
* process-test-resources 
* test-compile 
* process-test-classes 
* test 
* prepare-package
* package 
* pre-integration-test 
* integration-test 
* post-integration-test 
* verify 
* install 
* deploy

如果goals不输入内容，编译的时候会提示
[ERROR] No goals have been specified for this build. You must specify a valid lifecycle phase or a goal in the format.....

# 参考资料：
1. [Maven详解](http://www.cnblogs.com/hongwz/p/5456578.html)
2. [eclipse 配置 maven 编译代码](http://blog.csdn.net/vah101/article/details/24660795)
3. [maven3常用命令、java项目搭建、web项目搭建详细图解](http://blog.csdn.net/edward0830ly/article/details/8748986) 
