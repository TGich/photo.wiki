# ELK 搭建日志分析平台

## ELK 简介
<img src="http://ozhn5nrd3.bkt.clouddn.com/icon-elasticsearch-bb.png" width="" height="30" alt="kibana"/>Elasticsearch：分布式搜索和分析引擎，具有高可伸缩、高可靠和易管理等特点。基于 Apache Lucene 构建，能对大容量的数据进行接近实时的存储、搜索和分析操作。通常被用作某些应用的基础搜索引擎，使其具有复杂的搜索功能；

<img src="http://ozhn5nrd3.bkt.clouddn.com/icons-logstash.png" width="" height="30" alt="kibana"/>Logstash：数据收集引擎。它支持动态的从各种数据源搜集数据，并对数据进行过滤、分析、丰富、统一格式等操作，然后存储到用户指定的位置；

<img src="http://ozhn5nrd3.bkt.clouddn.com/icons-kibana.png" width="" height="30" alt="kibana"/>Kibana：数据分析和可视化平台。通常与 Elasticsearch 配合使用，对其中数据进行搜索、分析和以统计图表的方式展示；

## ELK 架构及场景
在每台应用服务所在服务器部署 Logstash 作为日志收集器收集各服务日志，日志数据经各个 Logstash 解析过滤后，被发送到 Elasticsearch 存储，最后由 Kibana 定制视图呈现给用户

![elk](http://ozhn5nrd3.bkt.clouddn.com/elkstack.png)

## ELK 部署配置

[ELK 下载地址](https://www.elastic.co/cn/products)

官网最新版本 6.0.0

本文使用版本 5.6.4

### Elasticsearch 安装

* 解压安装
```
$ tar zxvf elasticsearch-5.6.4.tar.gz
$ cd  elasticsearch-5.6.4
```

* 调整内存占用
```
$ vim config/jvm.options
-Xms512m
-Xmx1g
```

* 开放对外 ip，使用开发模式
```
$ vim config/elasticsearch.yml
network.host: 0.0.0.0
discovery.type: single-node
```

* 启动，后台模式 -d
```
$ ./bin/elasticsearch -d
```

* 测试
```
$ curl http://localhost:9200
{
  "name" : "vBj_mLd",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "zqRc450BRay20vJAjh1pRw",
  "version" : {
    "number" : "5.6.4",
    "build_hash" : "8bbedf5",
    "build_date" : "2017-10-31T18:55:38.105Z",
    "build_snapshot" : false,
    "lucene_version" : "6.6.1"
  },
  "tagline" : "You Know, for Search"
}
```

> 注意：</br>
> 运行 elasticsearch 需要非 root 用户；</br>
> 如外部访问 elasticsearch 失败请检查防火墙 9200 端口

### Logstash 安装

* 解压安装
```
$ tar zxvf logstash-5.6.4.tar.gz
$ cd  logstash-5.6.4
```

* 调整内存占用
```
$ vim config/jvm.options
-Xms512m
-Xmx1g
```

* 配置
```
$ touch config/logstash.conf
$ vim logstash.conf
input {
  stdin { }
  syslog {
    codec => json { charset => "UTF-8" }
  }
}
filter {
  mutate {
    replace => ["host","%LOGSTASH_IP%"]
  }
}
output {
  stdout { codec => rubydebug }
  elasticsearch {
    hosts => "%ELASTICSEARCH_IP%:9200"
    index => "logstash-%{+YYYY-MM-dd}"
  }
}
```

* 启动
```
$ ./bin/logstash -f ../config/logstash.conf
```

> 注意：Lostash 路径避免空格

### Kibana 安装

* 解压安装
```
$ tar zxvf kibana-5.6.4.tar.gz
$ cd  kibana-5.6.4
```

* 配置
```
$ vim config/kibana.yml
server.host: "0.0.0.0"
elasticsearch.url: "http://localhost:9200"
```

* 启动
```
$ ./bin/kibana
```

### logback.xml 配置

```
<!-- logstash 采集日志源 -->
<appender name="LOGSTASH"class="net.logstash.logback.appender.LogstashSocketAppender">
    <!-- logstash 服务器 IP -->
    <host>10.14.125.226</host>
    <!-- appname 的值为各服务名 -->
    <customFields>{"appname":"gateway"}</customFields>
    <encoder class="net.logstash.logback.encoder.LogstashEncoder">
        <throwableConverter class="net.logstash.logback.stacktrace.ShortenedThrowableConverter">
            <!--正则匹配的日志信息不输出-->
            <exclude>sun\.reflect\..*\.invoke.*</exclude>
            <exclude>net\.sf\.cglib\.proxy\.MethodProxy\.invoke</exclude>
            <exclude>org.*</exclude>
            <rootCauseFirst>true</rootCauseFirst>
        </throwableConverter>
    </encoder>
</appender>

<root level="DEBUG">
    <appender-ref ref="LOGSTASH"/>
</root>
```
