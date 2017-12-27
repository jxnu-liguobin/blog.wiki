  主要技术
1、JDK:1.8 (未使用1.8特性)<strong>修改->application-dev.properties, cmd-> java -jar blog.jar 即可运行项目<br>  
# 注：本地不要使用java -jar运行最好，需要改为发布的服务器路径而且坑多，使用eclipse运行application.java最好，使用war则需要添加一</br> 个转换和修改打包方方式具体百度。 主要需要修改配置如下：日志位置，索引位置，tomcat虚拟路径配置，sql url配置，https证书位置（我自</br> 己的会删除，CA的，也可以自己用jdk工具生成，不再赘述）</br>
# 均需要保证路径C:/web/uploads/存在（tomcat的虚拟路径，已经写死在代码中，默认在服务器与本机创建c:\web）</br>
# 在web里新建文件夹filenames,filenames存放静态资源file,则访问方式为ip:port/filenames/file,以此类推，注意Shiro拦截）</br>
# 2、前端模板：来自国产开源框架Layui社区的分享“不落阁”，含百度分享等插件</br>
3、全文检索：Lucene</br>
4、前端模板引擎：Thymeleaf3.0（nekohtml）</br>
5、字体：font-awesome<br></br>
6、代码高亮：prettify<br></br>
7、后台：SpringBoot1.5.8、Mybatis3.4.5、Mysql5.6</br>
8、验证：jquery-validate、Shiro</br>
9、日志：默认logback</br>
10、单元测试：Junit4</br>
11、数据库连接池：Druid(含sql与spring监控)</br>
12、JSON工具 ：fastjson</br>
13、web服务器:Tomcat8.5内嵌式 使用Https</br>
14、发布方式：Jar</br>
15、代码托管：github</br>
16、依赖管理：maven</br>
17、开发工具：MyEclipse2013 UE sublimetext</br>
18、缓存：Myabtis二级缓存（友情链接）,redis缓存（验证码）,ehcache（权限）</br>
# 主要功能，实体表，文章，文章分类，友情链接，点赞关系表，评论，留言。公告，博主信息表。多级评论暂未实现。</br>
[预览地址](www.dreamylost.cn)</br>
