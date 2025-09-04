# git 使用技巧
## ssh key配置
```
ssh-keygen -t rsa -C "xxx@xxx.com"
cat ~/.ssh/id_rsa.pub
```

## 机器初次使用git
需要添加用户即用户邮箱
```
git config --list;查看git的管理人员
全局配置
git config --global user.name "你的名字"
git config --global user.email "你的邮箱
本仓库配置
git config user.name "你的名字"
git config user.email "你的邮箱"
```
