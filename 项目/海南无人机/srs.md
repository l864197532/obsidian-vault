~~~
apt-get update && apt-get install -y net-tools curl iputils-ping


docker run -d \ --name srs-6-springboot \ # 容器名称 -p 1935:1935 -p 1985:1985 -p 8080:8080 \ # 端口映射 -v "F:\App\SRS\conf\srs.conf:/usr/local/srs/conf/srs.conf" \ # 挂载配置文件 -v "F:\App\SRS\data:/usr/local/srs/objs/nginx/html/record" \ # 挂载数据目录 ossrs/srs:v6.0.155 \ # 镜像名 /usr/local/srs/objs/srs -c /usr/local/srs/conf/srs.conf # 启动命令





docker run -d \

  --name srs-springboot-container \

  -p 1935:1935 \          # RTMP 推拉流端口

  -p 1985:1985 \          # SRS API 端口

  -p 8080:8080 \          # HTTP 访问端口

  -p 8123:8123 \

  -p 5060:5060 \          # SIP 端口

  -p 8000:8000/udp \      # UDP 端口

  -p 10080:10080/udp \    # UDP 端口

  -v $(pwd)/srs.conf:/usr/local/srs/conf/srs.conf \          # 挂载 SRS 配置

  -v $(pwd)/application.yaml:/app/config/application.yaml \ # 挂载 SpringBoot 配置

  -v $(pwd)/data:/usr/local/srs/objs/nginx/html/record \     # 挂载数据目录

  -v $(pwd)/videos:/app/videos \                            # 挂载视频文件目录

  -v $(pwd)/logs:/app/logs \                                # 挂载日志目录

  srs-springboot-app:latest

、







~~~



java -jar -Dspring.config.location=file:/tmp/application.yaml /tmp/srs-0.0.1-SNAPSHOT.jar

docker build -t srs-springboot-app:latest .

docker run -d --name srs-springboot-container -p 1935:1935 -p 1985:1985 -p 8080:8080 -p 8123:8123 -p 5060:5060 -p 8000:8000/udp -p 10080:10080/udp -v ${PWD}/srs.conf:/usr/local/srs/conf/srs.conf -v ${PWD}/application.yaml:/app/config/application.yaml -v ${PWD}/data:/usr/local/srs/objs/nginx/html/record -v ${PWD}/videos:/app/videos -v ${PWD}/logs:/app/logs -v ${PWD}/jars:/external-jar srs-springboot-app:latest


~~~yaml

MESSAGE_SERVICE_HOST: 172.16.1.20 #这里是依赖的message服务
MESSAGE_SERVICE_PORT: 10835
MYSQL_HOST: 172.16.1.20 #这里是依赖的mysql
MYSQL_PORT: 60831
MYSQL_USER: root
MYSQL_PASSWORD: 657ffee4
MAIN_BACKEND_SERVICE_HOST: 127.0.0.1 #这里是依赖的外部服务，用于获取eventName 和 taskName
MAIN_BACKEND_SERVICE_PORT: 8881  
SELF_HOST: 172.16.1.20 #这里是外部访问这个容器的ip
SELF_PORT: 10808 #这里是外部访问这个容器的port
server:
  address: 0.0.0.0
  port: 8123  # 服务监听端口
  servlet:
    context-path: /  # 应用上下文根路径
  compression:
    enabled: true    # 启用响应压缩

spring:
  application:
    name: srs-callback-service  # 应用名称
  profiles:
    active: dev  # 激活的开发环境
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
#    url: jdbc:mysql://host.docker.internal:3306/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    url: jdbc:mysql://${MYSQL_HOST}:${MYSQL_PORT}/srs?characterEncoding=utf8&serverTimezone=Asia/Shanghai
#    url: jdbc:mysql://localhost:3307/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai&connectTimeout=30000&socketTimeout=60000
#    url: jdbc:mysql://10.1.1.188:32727/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai
#    url: jdbc:mysql://172.16.1.20:10015/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai
#    url: jdbc:mysql://172.16.1.20:10015/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: ${MYSQL_USER}
#    password: 657ffee4
    password: ${MYSQL_PASSWORD}
#    password: xwsk123456
    druid:
      initial-size: 5
      min-idle: 0
      max-active: 20
      max-wait: 60000
      test-while-idle: true
      test-on-borrow: false
      test-on-return: false
      time-between-eviction-runs-millis: 60000
      min-evictable-idle-time-millis: 300000
      validation-query: SELECT 1 FROM DUAL
      stat-view-servlet:
        enabled:  true
csnd:
  huanyu-event:
    message:
      url: http://${MESSAGE_SERVICE_HOST}:${MESSAGE_SERVICE_PORT}/
mybatis-plus:
  configuration:
#    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl  # 控制台打印 SQL
    log-impl: org.apache.ibatis.logging.nologging.NoLoggingImpl  # 控制台打印 SQL
logging:
  level:
    root: INFO
    com.csnd.srs: DEBUG
  file:
    name: logs/srs-callback.log  # 日志文件路径
    max-size: 100MB  # 单个文件最大大小
    max-history: 30  # 保留天数
    total-size-cap: 3GB  # 总大小限制
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %highlight(%-5level) %cyan(%logger{36}) - %msg%n"
    file: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"
  logback:
    rollingpolicy:
      file-name-pattern: logs/srs-callback.%d{yyyy-MM-dd}.%i.log

# SRS回调服务器配置
srs:
  callback:
    path: /api/callback  # 回调API基础路径
    # SRS服务器需要配置的回调地址列表
    endpoints:
      on_connect: /on_connect
      on_publish: /on_publish
      on_unpublish: /on_unpublish
      on_play: /on_play
      on_stop: /on_stop
    security:
      enable: false  # 是否启用签名验证
      secret: "your_srs_secret"  # SRS使用的签名密钥
  record:
    output-base-path: /usr/local/srs/objs/nginx/html/record  #相对于springboot程序的地址（应该放在srs的nginx/html/record/下面）
#    public-url-base: http://localhost:8080/record
    public-url-base: http://localhost:8080/record #后续通过这个连接访问到录像文件
    #ffmpeg-path: C:/Users/87374/AppData/Local/Microsoft/WinGet/Packages/Gyan.FFmpeg.Shared_Microsoft.Winget.Source_8wekyb3d8bbwe/ffmpeg-7.1.1-full_build-shared/bin/ffmpeg.exe # 执行ffmpeg 时用到
    ffmpeg-path: /usr/bin/ffmpeg
    srs-api-url: http://127.0.0.1:1985/api/v1/streams # 访问SRS
#    srs-api-url: http://127.0.0.1:1985/api/v1/streams
    event-and-Task-name-url: http://${MAIN_BACKEND_SERVICE_HOST}:${MAIN_BACKEND_SERVICE_PORT}/HuanyuAlphaEventService/queryEventAndTask # 调用外部依赖
    hls-time: 5
    hls-list-size: 0
    rw-timeout-millis: 2000
    process-timeout-sec: 6
    file-strategy: copy
# HTTP客户端配置 (用于扩展功能)
http-client:
  connect-timeout: 5000  # 连接超时(ms)
  read-timeout: 10000    # 读取超时(ms)
  max-connections: 100  # 最大连接数

management:
  endpoints:
    web:
      exposure:
        include: health,info
  endpoint:
    health:
      show-details: always



daemon off;
pid /usr/local/srs/objs/srs.pid;
max_connections 1000;
srs_log_tank console;
srs_log_level trace;


listen              1935;

http_api {
    enabled         on;
    listen          1985;
}

http_server {
    enabled         on;
    listen          8080;
    dir             /usr/local/srs/objs/nginx/html;
}

vhost __defaultVhost__ {
    http_hooks {
        enabled         on;
        on_publish      http://localhost:8123/on_publish;
        on_unpublish    http://localhost:8123/on_unpublish;
        on_hls          http://localhost:8123/on_hls;
    }
 http_remux {
        enabled     on;
        mount       [vhost]/[app]/[stream].flv;
    }
    hls {
        enabled         on;
        hls_path        /usr/local/srs/objs/nginx/html;  
        hls_fragment    2;                                      
        hls_window      3600;
        hls_ts_file [app]/[timestamp].ts;
                                       
    }
}



~~~

## 从零开始构建 单容器 srs-jdk(/usr/local/app)
每次重启需要重新运行jar。
~~~
1.#运行基础srs6
docker run -d --name srs-6-deploy -v F:/App/SRS/conf/srs.conf:/usr/local/srs/conf/srs.conf -p 1935:1935 -p 1985:1985 -p 8080:8080 -p 8123:8123 -e SRS_DAEMON=off -e SRS_IN_DOCKER=on ossrs/srs:v6.0.155 /usr/local/srs/objs/srs -c /usr/local/srs/conf/srs.conf

2.#安装必要工具
# 更新软件源并安装工具（Ubuntu 20.04 基础） apt-get update && apt-get install -y ffmpeg vim openjdk-11-jdk net-tools curl

3.#复制jar和yaml
docker cp F:\App\SRS\deploy\srs-0.0.1-SNAPSHOT.jar srs-6-deploy:/usr/local/app/srs-0.0.1-SNAPSHOT.jar
docker cp F:\App\SRS\deploy\application.yaml srs-6-deploy:/usr/local/app/application.yaml

4. #启动jar
nohup java  -Dfile.encoding=UTF-8 -jar /usr/local/app/srs-0.0.1-SNAPSHOT.jar --spring.config.location=/usr/local/app/application.yaml > /usr/local/app/app.log 2>&1 &
tail -f /usr/local/app/app.log
ps -fp 6605
5. #修改配置文件后重启srs
   /usr/local/srs/objs/srs -t -c /usr/local/srs/conf/srs.conf
   pkill -SIGHUP srs
   ps aux | grep srs

6. 重启jar 
   ps -ef | grep srs-0.0.1-SNAPSHOT.jar
   kill -2 12345
nohup java -Dfile.encoding=UTF-8 -jar /usr/local/app/srs-0.0.1-SNAPSHOT.jar --spring.config.location=/usr/local/app/application.yaml  > /usr/local/app/app.log 2>&1 &
nohup java -Dfile.encoding=UTF-8 -jar /usr/local/app/srs.jar --spring.config.location=/usr/local/app/application.yaml  > /usr/local/app/app.log 2>&1 &
nohup java -Dfile.encoding=UTF-8 -jar /usr/local/app/srs.jar --spring.config.location=/usr/local/app/application_xqq.yaml  > /usr/local/app/app.log 2>&1 &

rtmp://61.240.156.49:60639/live/1ZNBHC900C00Bk/input/testuav

http://172.16.1.20:10888/live/1ZNBHC900C00Bk/input/testuav.flv

rtmp://61.240.156.49:60639/live/521632391826866176/output
http://172.16.1.20:10888/live/521632391826866176/output/testuav.flv
~~~
apt-get update && apt-get install -y wget
apt-get update && apt-get install -y lsof

~~~
curl -k -o sea.mp4 "https://minio-api.csnd.com/xqq/videos/sea.mp4"
curl -k -o long.mp4 "https://minio-api.csnd.com/xqq/videos/long.mp4"


rtmp://61.240.156.49:60639/live/521632391826866176/output/testuav
rtmp://61.240.156.49:60639/live/1ZNBHC900C00Bk/input/testuav

http://172.16.1.20:10888/live/1ZNBHC900C00Bk/input/testuav.flv
http://172.16.1.20:10888/live/521632391826866176/output/testuav.flv


nohup ffmpeg -re -i /usr/local/app/sea.mp4 -c:v copy -c:a aac -f flv "rtmp://61.240.156.49:60639/live/1ZNBHC900C00Bk/input/testuav" > sea.log 2>&1 &
nohup ffmpeg -re -i /usr/local/app/sea.mp4 -c:v copy -c:a aac -f flv "rtmp://172.16.1.20:60639/live/1ZNBHC900C00Bk/input/testuav" > sea.log 2>&1 &


grep -C 5 "截图失败" app.log

/usr/local/srs/objs/ffmpeg/bin/ffmpeg -rw_timeout 2000000 -i "rtmp://61.240.156.49:60639/live/1ZNBHC900C00Bk/input/testuav" -y -f image2 -vframes 1 -q:v 1 -skip_frame nokey /usr/local/output.jpg


~~~

## 使用dockerfile构建基础镜像、
~~~
1. 
FROM ossrs/srs:v6.0.155 # 安装所需工具 RUN apt-get update && \ apt-get install -y ffmpeg vim openjdk-11-jdk net-tools curl && \ rm -rf /var/lib/apt/lists/*

2.
docker build -t srs6-jdk11arm .   

3.
docker run -d --name srs6-jdk11arm -v F:/App/SRS/conf/srs.conf:/usr/local/srs/conf/srs.conf -p 1935:1935 -p 1985:1985 -p 8080:8080 -p 8123:8123 -e SRS_DAEMON=off -e SRS_IN_DOCKER=on srs6-jdk11arm:latest /usr/local/srs/objs/srs -c /usr/local/srs/conf/srs.conf

4.

docker cp F:\App\SRS\deploy\srs-0.0.1-SNAPSHOT.jar srs6-jdk11arm:/usr/local/srs/srs-0.0.1-SNAPSHOT.jar
docker cp F:\App\SRS\deploy\application.yaml srs6-jdk11arm:/usr/local/srs/application.yaml
~~~
http://172.16.1.20:60839/api/v1/streams/





~~~

/usr/local/srs/objs/ffmpeg/bin/ffmpeg -rtsp_transport tcp \ > -i rtsp://admin:hik123456@192.168.0.64:554/Streaming/Channels/103 \ > -vcodec libx264 -preset veryfast -tune zerolatency -acodec aac -f flv \ > rtmp://61.240.156.49:60639/live/101

