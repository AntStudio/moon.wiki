# 配置步骤
1.git clone下载代码

2.mvn clean package 编译打包代码

3.使用eclipse以maven项目导入

4.将项目的Deployment Assembly 增加如下配置 /target/moon/WEB-INF/lib     WEB-INF/lib

5.加入tomcat,运行服务器