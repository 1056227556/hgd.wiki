Welcome to the hgd wiki!
# 错误如下：
![](http://www.lxjn.club/content/uploadfile/202011/17ba1605864939.png)
----
# 原因：
myBatistaplus代码生成器生成的代码
----
# 解决办法：
方法一、给mapper层代码加上@Mapper注解。
方法二、在启动类上加@MapperScan("​mapper​包的引用路径")注解。