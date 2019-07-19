
##  kafka 的java 客户端学习和源码分析
注意：这里的client 使用的是
<dependency>
    <groupId>org.apache.kafka</groupId>
    <artifactId>kafka-clients</artifactId>
    <version>2.0.0</version>
</dependency>

参考：
 https://mvnrepository.com/artifact/org.apache.kafka/kafka-clients 

## 博客地址
#### [写在前面](https://blog.csdn.net/m15517986455/article/details/94862376)
#### [1 官方入门demo](https://blog.csdn.net/m15517986455/article/details/94863942)
#### [2 KafkaProducer初探](https://blog.csdn.net/m15517986455/article/details/94867725)
#### [3 KafkaProducer实例化-初始化配置](https://blog.csdn.net/m15517986455/article/details/94890296)
#### [4 KafkaProducer实例化-核心构造方法](https://blog.csdn.net/m15517986455/article/details/94908960)
#### [5 KafkaProducer发送消息简要流程](https://blog.csdn.net/m15517986455/article/details/95333565)
#### [6 producer拦截器源码分析](https://blog.csdn.net/m15517986455/article/details/95333748)
#### [7 Serializer分析和源码解读.md](https://blog.csdn.net/m15517986455/article/details/95011811)
#### [7-1 序列化集成 Kryo](https://blog.csdn.net/m15517986455/article/details/95182679)
#### [7-2 序列化集成ptotobuf](https://blog.csdn.net/m15517986455/article/details/95183700)
#### [8 初始化分区器和DefaultPartitioner分区实现分析](https://blog.csdn.net/m15517986455/article/details/94912118)
#### [9 producer发送消息-追加到缓存分析](https://blog.csdn.net/m15517986455/article/details/95936673)

### 结构介绍：
 learn1：快速入门

 learn2: 自定义拦截器，自定义序列化器，引入源码，会对源码进行分析注释

 ....

### 更新记录:
2019/6/19   更改learn2结构，引入kafka源码，方便分析源码时对源码进行注释
2019/6/20   KafkaProducer核心构造方法源码分析，配置的初始化细节源码分析，
