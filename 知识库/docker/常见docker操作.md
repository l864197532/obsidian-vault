1. 镜像管理
	1. 查看本地镜像 docker images | grep nginx
	2. 拉取镜像 docker pull nginx:alpine
	3. 删除镜像 docker rmi nginx
	4. 构建镜像 docker build -t my-app .    （得有Dockerfile）
	5. 导出镜像 docker save my-app > app.tar
	6. 导入镜像 docker load < app.tar
2. 容器管理​
	1. 启动容器 docker run -d -p 80:80 --name web nginx
	2. 查看容器 `docker ps -a`（显示所有容器）
	3. 停止容器 docker stop web
	4. 启动已停止的容器 docker start web
	5. 重启容器 docker restart web
	6. 删除容器 `docker rm -f web`（强制删除）
	7. 进入容器 docker exec -it web bash
	8. 查看日志 `docker logs -f web`（实时跟踪）
	9. 查看资源占用 docker stats web
3. 网络管理
	1. 查看网络 docker network ls
	2. 创建网络 docker network create my-net
	3. 连接容器到网络 docker network connect my-net web
	4. 查看网络详情 docker inspect my-net
4.  数据卷管理​
	1. 查看数据卷 docker volume ls
	2. 创建数据卷 docker volume create app-data
	3. 查看详情 docker volume inspect app-data
	4. 挂载数据卷 docker run -v app-data:/data app
5. Docker Compose 命令​
	1. 启动服务 `docker-compose up -d`（后台运行）
	2. 停止服务 `docker-compose down 
	3. 查看服务状态 docker-compose ps
	4. 查看日志 docker-compose logs -f web
6. 调试与排错
	1. 查看容器/镜像详情 docker inspect web
	2. 查看容器进程 docker top web
	3. 查看容器文件变更  docker diff web
	4. 复制文件 docker cp web:/app/logs ./logs