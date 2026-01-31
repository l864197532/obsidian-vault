1. 打包自己下载的镜像
	可以是自己下载的公共镜像
2. 给镜像打私有仓库标签
	docker tag my-springboot-app:1.0 docker-host.csnd.com/your-project/springboot-app:1.0
3.  登录并推送
	docker login docker-host.csnd.com
	账户密码可能是admin / xwsk123456
	docker push docker-host.csnd.com/your-project/springboot-app:1.0
4. 查看镜像构建历史​
	docker history [镜像名或ID]
5. 查看镜像详细信息​
	docker inspect [镜像名或ID]
6. 查看镜像构建过程（Dockerfile 逆向）​
	docker run --rm -v /var/run/docker.sock:/var/run/docker.sock alpine/dfimage [镜像名]
7. 导出镜像并分析​
	docker save my-springboot-app:1.0 -o my-image.tar

