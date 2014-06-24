# 准备工作
* 在本地安装好maven的环境并配置到eclipse，
  参看:http://www.cnblogs.com/dcba1112/archive/2011/05/01/2033805.html
* 安装github的运行的环境，
  参看:https://help.github.com/articles/set-up-git
* 了解一些关于使用git客户端的命令，http://dfdf
  参看:http://blog.csdn.net/gemmem/article/details/7290125

# 部署项目
1. 打开地址：https://github.com/AntStudio/moon，在右下角的复制moon项目的网络git仓库地址(在https的下面)，
   比如https://github.com/AntStudio/moon.git
2. 打开本地git客户端的命令行，执行命令，git clone https://github.com/AntStudio/moon.git
3. 此时在当前目录下面便生成了一个moon的文件夹，这就表示项目已经被clone到本地了。
   然后进行该项目的根目录，执行，mvn eclipse:eclipse 把git项目转化为eclipse可以识别处理的项目。
4. 在moon的跟目录下(命令行里面)执行mvn compile,编译项目，解决包依赖。
5. 在eclipse里面导入该项目，到 ..\moon\src\main\webapp\WEB-INF\config里面修改DBPool.properties,配置自己本地的数据库信息。
6.最后再把项目部署到tomcat里面。
  (eclipse配置tomcat参看:http://jingyan.baidu.com/article/ca2d939dd90183eb6d31ce79.html)