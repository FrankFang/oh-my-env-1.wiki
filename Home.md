# 如何配置

## 创建 ssh key 并上传到 GitHub

运行命令

```bash
ssh-keygen -t ed25519 -C "你的邮箱"
```

然后一直按回车。接着输入命令

```bash
cat ~/.ssh/id_ed25519.pub
```

将得到的内容上传到 GitHub 对应的[网页](https://github.com/settings/ssh/new)中。