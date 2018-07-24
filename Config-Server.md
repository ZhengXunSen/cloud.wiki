# #Config-server创建使用<br/>
## 1. 配置文件说明<br/>
   *  `spring.cloud.config.server.git.uri=`git地址
   * `spring.cloud.config.username=`git仓库用户名(如果是私有库则需用户名密码)<br/>
   * `spring.cloud.config.password=`git仓库密码
   * `spring.cloud.config.server.git.search-paths='{profile}'`> 配置仓库路径 –这里写成’{profile}’是为了能让后面的服务在不同环境下动态的去获得相对应的目录下的配置环境/{application}/{profile}[/{label}] ，/{application}-{profile}.yml ，/{label}/{application}-{profile}.yml ，/{application}-{profile}.properties ，/{label}/{application}-{profile}.properties
   * `spring.cloud.config.label=`配置仓库的分支<br/>
***
## 2.启动类配置<br/>
   * 在启动类上加入注解`@EnableConfigServer`
***

## 3.项目作用<br/>
   * 作为分布式配置中心，统一管理配置文件
***




   