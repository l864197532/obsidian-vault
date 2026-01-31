* 假设有文件目录结构

~~~
xqq-event
|-xqq-api
|-xqq-servser
|-Dockerfile
|-deploy.log
~~~

1. 在idea中自定义设置maven命令

Run->Edit Configurations->add New Configuration->Maven

在Run中设置下面的命令，配置Working directory 为xqq-servser

~~~ xml
deploy --log-file ../deploy.log -f pom.xml
~~~

2. 在XXX-server中引入插件

```xml
            <plugin>
                <groupId>com.example</groupId>
                <artifactId>dockerfile-updater-plugin</artifactId>
                <version>1.0-SNAPSHOT</version>
                <executions>
                    <execution>
                        <id>update-dockerfile</id>
                        <phase>deploy</phase> <!-- 将插件设置为在 deploy 阶段执行 -->
                        <goals>
                            <goal>update-dockerfile</goal> <!-- 插件的目标名称 -->
                        </goals>
                    </execution>
                </executions>
            </plugin>
```

这个插件会读取deploy.log中的信息，提取出版本号，并且修改Dockerfile中VERSION_CODE

假设Dockerfile中的内容是：

~~~java
FROM docker-host.csnd.com/openjdk:11-1.0.1-csnd

ARG VERSION=1.0.0-SNAPSHOT
ARG VERSION_CODE=1.0.0-20240920.032846-10
~~~

3. 双击Run Confiurations下的 xqq-server [deploy,--log-file...]即可完成deploy以及修改Dockerfile。

