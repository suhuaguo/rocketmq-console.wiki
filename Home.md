感谢RocketMQ 开源社区，这个项目是基于开源社区进行改造的！界面和阿里的 ONS 控制台的界面差不多。

1、本系统提供了非常简单的安全登陆、权限控制的功能，具体请看看 Spring Security。其中，密码的加密方法：
    BCryptPasswordEncoder gg = new BCryptPasswordEncoder();
    String pass = gg.encode("bill");    // bill 为明文
    System.out.println("pass----"+pass);    // pass 为加密后的字符串

2、本系统的特色
   提供了 TPS 的查看，绘图通过百度的Echart 来显示。
   可以查看消费者的最后消费时间，可能时间不太准，因为 Rocketmq 的消费者 非实时地把消费信息推送到 broker .
   Topic 的功能的说明，这个保存到数据库中。
   提供了只为某个消费者投递消息，可以验证消费者是否在线等等问题。
   有很多都是可以通过链接的方式进行跳转的！
   添加报警模块，将日志推送到 logstash 中，并提供了报警！定时任务检查消费者的进度是否落后了！

3、如果使用：
   1、由于本系统需要统计 TPS ，需要使用到数据库的。数据库的地址配置在 daily.properties 这个文件中配置，具体发布使用哪个配置文件
      ，需要看看 pom.xml 中的配置

   2、如果配置 nameserver 地址和 broker 地址
      security.properties 在这里进行配置即可。
4、再次说明一次，本系统需要数据库的，关于表的创建语句，我就不贴出来了。因为持久层用的是 MyBatis 。自己抄抄语句的就可以啦！

5、查询消息的时候，可能显示消息体的地方有点问题。应该问题不太的，各位可能需要改改哦！

6、谢谢开源社区。谢谢Rocketmq








