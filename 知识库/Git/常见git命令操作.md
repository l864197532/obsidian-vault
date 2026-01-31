1. 仓库操作​
	1. 初始化新仓库 git init my-project
	2. 克隆远程仓库 git clone https://github.com/user/repo.git
	3. 查看远程仓库地址 git remote -v
	4. 添加远程仓库 git remote add origin https://github.com/user/repo.git
2. 代码提交
	1. 查看文件状态 git status
	2. 添加文件到暂存区  git add
	3. 提交到本地仓库 git commit -m "fix: 修复登录bug"
3.  分支管理
	1. 查看分支 `git branch -a`（含远程分支）
	2. 切换分支 git checkout dev
	3. 合并分支 git merge dev
	4. 变基操作 git rebase main
	5. 删除分支 git branch -d old-feature
4. 远程同步
	1. 拉取远程更新 git pull origin main
	2. 推送到远程 ​git push origin dev
	3. 获取远程更新（不合并） git fetch origin
5. 撤销操作
	1. 撤销工作区修改 git restore file.txt
	2. 回退提交 git reset --soft HEAD~1
	3. 撤销指定提交 git revert abc123
6. 日志与比对
	1. 查看提交历史 git log --oneline --graph
	2. 比对文件差异 git diff 
	3. 查看提交详情 git show abc123
7. submodule
	1.  添加子模块 git submodule add <仓库URL> <路径>
	2. 克隆含子模块的项目​ git clone --recursive <主项目URL>
	3. 更新子模块​ git submodule foreach git pull
	

一般工作需要用到的流程
1. 克隆后更新子模块
2. 使用自己的分支开发
3. 切换至主分支，并且更新最新主分支的代码
4. 切换自己的分支，rebase 主分支，并且git push 提交mr