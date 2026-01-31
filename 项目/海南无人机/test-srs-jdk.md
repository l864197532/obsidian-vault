~~~yaml
MESSAGE_SERVICE_HOST: 172.16.1.20 #这里是依赖的message服务  
MESSAGE_SERVICE_PORT: 13492  
MYSQL_HOST: 172.16.1.20 #这里是依赖的mysql  
MYSQL_PORT: 11349  
MYSQL_USER: root  
MYSQL_PASSWORD: 657ffee4  
MAIN_BACKEND_SERVICE_HOST: 172.16.1.20 #这里是依赖的外部服务，用于获取eventName 和 taskNameMAIN_BACKEND_SERVICE_PORT: 60843  
SELF_HOST: 172.16.1.20 #这里是外部访问这个容器的ip  
SELF_PORT: 13499 #这里是外部访问这个容器的8080port  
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
  datasource:  
    driver-class-name: com.mysql.cj.jdbc.Driver  
    #    url: jdbc:mysql://host.docker.internal:3306/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai  
    url: jdbc:mysql://${MYSQL_HOST}:${MYSQL_PORT}/srs?characterEncoding=utf8&serverTimezone=Asia/Shanghai  
    #    url: jdbc:mysql://localhost:3307/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai&connectTimeout=30000&socketTimeout=60000  
    #    url: jdbc:mysql://10.1.1.188:32727/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai    #    url: jdbc:mysql://172.16.1.20:10015/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai    #    url: jdbc:mysql://172.16.1.20:10015/srs?useSSL=false&characterEncoding=utf8&serverTimezone=Asia/Shanghai    username: ${MYSQL_USER}  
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
    #    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl  # 控制台打印 SQL    log-impl: org.apache.ibatis.logging.nologging.NoLoggingImpl  # 控制台打印 SQLlogging:  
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
    public-url-base: http://${SELF_HOST}:${SELF_PORT}/record #后续通过这个连接访问到录像文件  
    #ffmpeg-path: C:/Users/87374/AppData/Local/Microsoft/WinGet/Packages/Gyan.FFmpeg.Shared_Microsoft.Winget.Source_8wekyb3d8bbwe/ffmpeg-7.1.1-full_build-shared/bin/ffmpeg.exe # 执行ffmpeg 时用到  
    ffmpeg-path: ffmpeg  
    srs-api-url: http://172.16.1.20:13497/api/v1/streams # 访问SRS  
    #    srs-api-url: http://127.0.0.1:1985/api/v1/streams    event-and-Task-name-url: http://${MAIN_BACKEND_SERVICE_HOST}:${MAIN_BACKEND_SERVICE_PORT}/HuanyuAlphaEventService/queryEventAndTask # 调用外部依赖  
    task-status-url: http://${MAIN_BACKEND_SERVICE_HOST}:${MAIN_BACKEND_SERVICE_PORT}/HuanyuAlphaEventService/queryTask  
    hls-time: 5  
    hls-list-size: 0  
    rw-timeout-millis: 2000  
    process-timeout-sec: 6  
    file-strategy: copy  
    root-path: /usr/local/srs/objs/nginx/html  # 根据实际路径配置  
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
  
  
minio:  
  endpoint: "http://172.16.1.29:9000"  
  accessKey: "XZep9gFzGLhyZUNhPStn"  
  secretKey: "8oqnXgnkltNH4plv1ROPeG4mGKOgIhTR5ECi5b8f"  
  bucketUrl: "https://minio-api.csnd.com/xqq/"  
  bucketName: "xqq"  
  basePath: "videos"

~~~

