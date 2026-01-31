~~~ css
[Servlet 容器层]   （Tomcat / Jetty）
        ↓
    Filter 链执行 (javax.servlet.Filter)
        ↓
DispatcherServlet （Spring MVC 核心控制器）
        ↓
HandlerInterceptor.preHandle()
        ↓
Controller 方法执行
        ↓
HandlerInterceptor.postHandle()
        ↓
DispatcherServlet 生成响应
        ↓
HandlerInterceptor.afterCompletion()
        ↓
Filter 链返回响应
        ↓
[Response 写回客户端]
~~~

