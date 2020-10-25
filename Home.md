### 添加(add)
`git add .`
“.” 指的所有更新、新增、删除文件
2.保存(commit)
git commit –m “备注保存信息”
3.提交(push)
	git push origin xxxx
注：xxxx: 远程分支名称
4.拉取(pull)
	git pull (获取所有远程更新内容)
	git pull origin xxxx(获取远程分支内容)
	注：xxxx: 远程分支名称
5.检查状态(status)
git status 
6.合并代码(merge)
	git merge xxxx (合并分支代码)
	注: xxxx: 合并分支名称

7.查看本地分支
	git branch
8.查看远程分支
	git branch –r
9.查看所有分支
	git branch –a
10.获取远程分支
	git checkout -b release origin/release
11.创建分支
	git branch xxxx
	注：xxxx: 新分支名称
12.创建本地分支并立即切换到该分支下
	git checkout –b xxxx
	注：xxxx: 新分支名称;  提交远程分支参照（3）


13.删除本地分支
	git branch –d xxxx
	注：xxxx: 本地分支名称

14.删除本地远程分支
	git branch –r –d origin/xxxx
xxxx: 远程分支名称
15.删除远程服务器上分支
	git push origin –d xxxx 
	xxxx: 远程分支名称
16.切换分支
	git checkout xxxx
	xxxx: 切换到分支名称
17.创建TAG
	git tag xxxx
	xxxx: 创建TAG名称

18.切换到TAG
	git checkout xxxx
	xxxx: TAG名称

19.同步到远程TAG
	git push origin --tag xxxx
	xxxx：本地TAG名称
20.获取远程TAG
	git fetch origin tag xxxx
xxxx: tag名称
21.删除本地TAG
git tag –d xxxx
xxxx 本地分支名称
22.删除服务器远程分支
	git push origin –d tag xxxx
	xxxx: tag名称

23.代码回滚
	git reset --hard xxxx
	xxxx: 回滚到指定commit的SHA码
24.查看日志
	git log  (查看所有日志)
	git log -10 (查看最近10条日志) 
	git log –oneline (查看历史记录的简洁的版本)
	git log –oneline –graph (显示ASCII 图像表示分支合并历史)

25.获取完整commit id：
git rev-parse HEAD
26.获取short commit id：
git rev-parse --short HEAD
27.校验分支代码完整性：在两次提交之间找到最佳共同祖先以用于三向合并
git merge-base master release


28.查看最近n次提交的修改
git log -p -n
29.追加提交，它可以在不增加一个新的commit-id的情况下将新修改的代码追加到前一次的commit-id中，
git commit –amend
30.查看某次commit的内容
git show commit_id

查看当前分支是哪个分支：
git reflog --date=local | grep 查询分支名称
