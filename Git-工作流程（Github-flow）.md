

## 参考资料

https://zhuanlan.zhihu.com/p/39148914

https://cloud.google.com/architecture/devops/devops-tech-trunk-based-development?hl=zh-cn

所有开发基于主干完成。

## 流程

当开放人员在进行项目功能迭代开发时，基于 master 分支，新建一个分支出来：

git checkout -b feat/feedback master

之后我们在 feat/feedback 分支进行 A 功能迭代，提交代码到本地仓库。

当我们功能开发完成之后，若是有其他人在同一个项目上进行 B 功能的开发，那么我们在 push 本地代码之前，检查 feat/feedback 分支是否部分落后于上游（upstream） master 分支：

git checkout master
git pull
git log feat/feedback..master

如果没有输出任何提交信息的话，即表示 feat/feedback 分支 相对于 master 分支 是 最新（up-to-date）的。如果有输出的话去执行 git merge --no-ff ，提交路线图就会分叉，为了得到一个干净清爽的提交路线图，合并前最好先执行：

git checkout feat/feedback
git rebase master

这会将整个工作分支移到 master 分支的前面（HEAD），可以使 feat/feedback 分支与上游（upstream） master 分支同步，最后我们将代码推送到远端（origin）分支。

git push origin feat/feedback

这样 pull request 通过之后，feat/feedback 分支的代码执行合并操作之后，commit 历史拼接到更新到最新的 master 分支之后，最终得到一个干净舒服的提交线图。