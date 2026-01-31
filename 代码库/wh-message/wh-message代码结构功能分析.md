
# 1. 代码结构分析

wh-api——先定义接口内容

wh-message——internal.service.whmessage.go 实现接口内容（类比controller）

wh-message——[internal.biz](http://internal.biz).message.go 与业务相关的一些函数内容（类比service）

wh-message——internal.data.message.go 进一步实现（类比dao）

wh-message——internal.data.go 具体与数据库交互（类比redis工具类）

# 2. HTTP

在wh-api中定义正常的proto文件内容，其中包含了映射规则，在message.proto中定义了7个方法。

在 wh-message的service.whmessage.go 中有这7种函数的具体实现方式。

在 huanyu-alpha-event中 涉及到其中4种函数，采用webclint对其进行请求。

# 3. WebSocket

在wh-message的server.http.go种包含ws的映射规则，有两个WebSocket连接，分别是NewWsNoticeService（消息通知） 以及 NewWsChatService（即时聊天）。

1. ## NoticeService
    

使用ws的话可以采用NewWsNoticeService（消息通知）的方式，指定MsgType。如果有新的ws需求的话，可以在**wh-api中新增一个MsgType**，后端通过用/wh/message/sendNotice 发送给wh-message服务，wh-message会通过ws发送给前端（首先把消息存入redis，然后讲发送ws管道），前端收到消息后会进行对应处理。

1. ## ChatService
    

### 点击发起对话：

1. ListConversations

获取当前用户相关聊天室。

1. createChatRoom

创建一个与你选中的用户的聊天室

1. listOrganizationsForeRoleAndLayer

### 点击具体个人的聊天：

1. listChatMember

获取这个聊天室的成员信息

1. wh/message/chatMsgList

获取消息列表

### 发送文本消息

1. wh/message/sendChatMsg

### 发送其他格式的消息

1. 前端会先调用文件上传服务，将数据传至minio中，返回一段链接，然后调用wh/message/sendChatMsg
    

# 4. 总结

wh-message 是一个包含即时聊天以及消息通知的系统。该系统主要与wh进行一起使用，其消息通知模块也被其他应用所使用，主要用于ws及时反馈消息。

其他系统如果想使用消息通知模块的话，需要自己在wh-api中定义自己需要的消息类型，修改wh-api后记得要新增一个版本的tag并且进行deploy。然后在自己的后端系统中引用wh-api，使用自己的消息类型向/wh/message/sendNotic 发送消息。前端接收到对应消息后进行后续处理。

  

20250526补充-->ws链接依靠uid，但是存在问题，同一个用户打开多个tab页面后，旧tab页面的ws连接会中断。

  

[在线金山文档](https://www.kdocs.cn/l/ci7FJsJVFH1Q)