##  centos7环境下docker安装zookeeper及kafaka<br/>
   ###  zookeeper安装：<br/>
      * 拉取镜像创建并启动容器：docker run -d --name zookeeper --publish 2181:2181 --volume /docker/zookeeper/data/localtime:/etc/localtime zookeeper:latest
***
### kafka安装<br/>
    * 拉取镜像创建并启动容器：docker run -d --name kafka --publish 9092:9092 --link zookeeper --env KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 --env KAFKA_ADVERTISED_HOST_NAME=localhost --env KAFKA_ADVERTISED_PORT=9092 --volume /etc/localtime:/etc/localtime wurstmeister/kafka:latest

***

