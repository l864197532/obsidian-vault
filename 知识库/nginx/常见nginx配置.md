F:\APP\NGINX/
│
├── 📁 conf/
│   ├── 🌟 nginx.conf          # Nginx主配置文件
│   ├── cacert.pem            # SSL证书
│   └── private.key          # SSL私钥
│
├── 📁 html/
│   ├── 🌟 index.html          # 前端页面
│   ├── style.css            # 样式文件
│   └── cache-test.json      # 缓存测试文件
│
├── 📁 ws-server/
│   └── 🌟 ws-server.js        # Node.js后端服务
│
├── 📁 logs/                  # Nginx日志目录
├── 📁 cache/                 # Nginx缓存目录
│
└── 🌟 docker-compose.yml     # Docker服务编排文件
## nginx.conf

~~~ c


worker_processes auto;

events {
    worker_connections 1024;
}

http {

    # 字符集设置
    charset utf-8;
    charset_types text/html text/css application/javascript application/json;

    # WebSocket升级映射
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       80;
        server_name localhost;
        return 301 https://$server_name$request_uri;
        location / {
            root /usr/share/nginx/html;
            try_files $uri $uri/ /index.html;
            # 添加调试头
            add_header X-File-Path "$document_root$uri";
        }
    }

    server {
        listen       443 ssl;
        server_name  localhost;

        # SSL配置
        ssl_certificate /etc/nginx/ssl/cacert.pem;
        ssl_certificate_key /etc/nginx/ssl/private.key;
        ssl_session_timeout 5m;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384;
        ssl_prefer_server_ciphers on;

        # WebSocket代理
        location /ws/ {
            proxy_pass http://ws-server:8000;  # 改为使用服务名
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header Host $host;
            
            # 超时设置
            proxy_read_timeout 3600s;
            proxy_send_timeout 3600s;
        }

        location /api/ {
            # 关键修改：使用http协议
            proxy_pass http://ws-server:8000;
            # 关键修改：保留原始请求参数
            proxy_pass_request_uri on;
            # 禁用静态文件缓存干扰
            proxy_cache off;
            proxy_no_cache 1;
            # 必须的代理头
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;  # 传递原始协议
            
            # 调试头
            add_header X-Backend-Address "$upstream_addr";
            add_header X-Proxied-Path "$request_uri";
        }

        # 默认请求处理
        location / {
            root /usr/share/nginx/html;
            try_files $uri $uri/ /index.html;
            
            # 禁止缓存HTML文件
            add_header Cache-Control "no-store, no-cache, must-revalidate";
            expires 0;
        }

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
            root /usr/share/nginx/html;
        }
    }
}



~~~
## ws-server.js

~~~ js
const WebSocket = require('ws');

const http = require('http');

  

// 创建HTTP服务器

const server = http.createServer((req, res) => {

    console.log('收到请求:', req.method, req.url);

    // 修改为路径前缀匹配

    if (req.url.startsWith('/api/time')) {

        res.writeHead(200, {

            'Content-Type': 'application/json',

            'Cache-Control': 'no-store' // 禁用缓存

        });

        res.end(JSON.stringify({

            time: new Date().toISOString(),

            from: 'nodejs-backend',

            query: req.url.split('?')[1] || '无参数' // 调试用

        }));

    }

});

  

// 在HTTP服务器上挂载WebSocket

const wss = new WebSocket.Server({ server });

  

wss.on('connection', (ws) => {

    console.log('New WebSocket connection');

    ws.send('欢迎连接WebSocket');

  

    ws.on('message', (msg) => {

        console.log('Received message:', msg);

        ws.send(`回声: ${msg}`);

    });

  

    ws.on('close', () => {

        console.log('WebSocket disconnected');

    });

});

  

// 统一监听8000端口

const PORT = 8000;

server.listen(PORT, () => {

    console.log(`HTTP服务运行在: http://localhost:${PORT}`);

    console.log(`WebSocket服务运行在: ws://localhost:${PORT}`);

});

  

// 错误处理

server.on('error', (err) => {

    console.error('Server error:', err);

});

  

wss.on('error', (err) => {

    console.error('WebSocket error:', err);

});
~~~


## index.html
~~~html
<!DOCTYPE html>

<html>

  

<head>

    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">

    <title>Nginx功能测试</title>

    <link rel="stylesheet" href="/style.css">

    <style>

        .test-section {

            margin: 20px 0;

            padding: 15px;

            border: 1px solid #ddd;

        }

  

        #ws-status,

        #cache-result,

        #proxy-result {

            padding: 10px;

            margin: 10px 0;

            background: #f0f0f0;

        }

  

        button {

            padding: 8px 15px;

            margin-right: 10px;

        }

    </style>

</head>

  

<body>

    <h1>Nginx功能测试</h1>

  

    <!-- WebSocket测试区块 -->

    <div class="test-section">

        <h2>WebSocket测试</h2>

        <div id="ws-status">状态: 未连接</div>

        <button onclick="connectWS()">连接</button>

        <button onclick="sendMessage()">发送测试消息</button>

        <div id="ws-log"></div>

    </div>

  

    <!-- 缓存测试区块 -->

    <div class="test-section">

        <h2>静态缓存测试</h2>

        <div id="cache-result">点击测试按钮检查缓存状态</div>

        <button onclick="testCache()">测试缓存</button>

        <div>说明：测试/cache-test.json的缓存状态</div>

    </div>

  

    <!-- 反向代理测试区块 -->

    <div class="test-section">

        <h2>反向代理测试</h2>

        <div id="proxy-result">点击测试按钮获取API数据</div>

        <button onclick="testProxy()">测试API代理</button>

        <div>说明：测试/api/time的反向代理</div>

    </div>

  

    <script>

        // WebSocket功能

        let ws;

        function connectWS() {

            ws = new WebSocket('wss://' + window.location.host + '/ws/');

            ws.onopen = () => {

                document.getElementById('ws-status').innerHTML = '状态: 已连接';

                document.getElementById('ws-status').style.background = '#d4edda';

            };

            ws.onmessage = (e) => {

                document.getElementById('ws-log').innerHTML += `收到: ${e.data}<br>`;

            };

        }

  

        function sendMessage() {

            if (ws) ws.send('测试消息 ' + new Date().toLocaleTimeString());

        }

  

        // 缓存测试功能

        async function testCache() {

            try {

                const res = await fetch('/cache-test.json?v=' + Date.now());

                const data = await res.json();

                const cacheStatus = res.headers.get('X-Cache-Status') || '未知';

  

                document.getElementById('cache-result').innerHTML = `

            缓存状态: <strong>${cacheStatus}</strong><br>

            数据: ${data.message || '无数据'}<br>

            路径: ${res.headers.get('X-File-Path')}

        `;

            } catch (err) {

                document.getElementById('cache-result').innerHTML = `

            错误: ${err.message}<br>

            请检查控制台

        `;

                console.error(err);

            }

        }

  

        async function testProxy() {

            try {

                const url = `https://${window.location.host}/api/time?_=${Date.now()}`;

                console.log('请求URL:', url); // 调试

  

                const res = await fetch(url, {

                    headers: { 'Accept': 'application/json' }

                });

  

                // 强制检查Content-Type

                if (!res.headers.get('content-type')?.includes('json')) {

                    throw new Error(`响应不是JSON格式: ${await res.text()}`);

                }

  

                const data = await res.json();

                document.getElementById('proxy-result').innerHTML = `

            成功获取数据：<br>

            时间：${data.time}<br>

            携带参数：${data.query}

        `;

            } catch (err) {

                console.error('完整错误:', err);

                document.getElementById('proxy-result').innerHTML = `

            <span style="color:red">请求失败：${err.message}</span>

        `;

            }

        }

    </script>

</body>
</html>
~~~

## docker-compose
~~~ yaml
version: '3.8'

services:
  nginx:
    image: nginx:stable
    container_name: my-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./html:/usr/share/nginx/html
      - ./conf/nginx.conf:/etc/nginx/nginx.conf
      - ./logs:/var/log/nginx
      - ./cache:/var/cache/nginx
      - ./conf/cacert.pem:/etc/nginx/ssl/cacert.pem
      - ./conf/private.key:/etc/nginx/ssl/private.key
    depends_on:
      - ws-server
    restart: unless-stopped

  ws-server:
    image: node:14
    container_name: ws-server
    working_dir: /app
    volumes:
      - ./ws-server:/app
    ports:
      - "8000:8000"
    command: >
      sh -c "npm install ws && node ws-server.js"
    restart: unless-stopped
    ~~~
