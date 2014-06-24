### 准备工作
* 在本地安装好maven的环境并配置到eclipse，
  参看:http://www.cnblogs.com/dcba1112/archive/2011/05/01/2033805.html
* 安装github的运行的环境，
  参看:https://help.github.com/articles/set-up-git
* 了解一些关于使用git客户端的命令，
  参看:http://blog.csdn.net/gemmem/article/details/7290125

### 部署项目
1. 前往moon的网络地址(https://github.com/AntStudio/moon ),到右下角复制moon项目的git仓库地址(在https的下面)。
2. 打开本地git客户端的命令行，执行命令，`git clone https://github.com/AntStudio/moon.git`
3. 此时在当前目录下面便生成了一个moon的文件夹，这就表示项目已经被clone到本地了。
   然后进行该项目的根目录，执行, `mvn eclipse:eclipse` 把git项目转化为eclipse可以识别处理的项目。
4. 在moon的跟目录下(命令行里面)执行 `mvn compile` ,编译项目，解决包依赖。
5. moon使用mysql数据库,请到本地的数据库里面创建一个空的数据库。
6. 在eclipse里面导入该项目，到 ..\moon\src\main\webapp\WEB-INF\config里面修改DBPool.properties,配置自己本地的数据库信息。
7. 最后再把项目部署到tomcat里面,在moon项目上面右击选择Properties,打开配置窗口，配置发布的路径及jar包，如下图。
  ![配置图片不可见](http://b335.photo.store.qq.com/psb?/V13ALd7T3piPgv/P9rHbUXudWq6XIk*zQBXKT4OErPEuHy4X0EEPmORHE8!/b/dKyArsfhHwAA&bo=zQOAAgAAAAABAGs!&rf=viewer_4)
  (eclipse配置tomcat参看:http://jingyan.baidu.com/article/ca2d939dd90183eb6d31ce79.html)