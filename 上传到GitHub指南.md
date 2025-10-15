# 将项目上传到GitHub的详细步骤

## 前提条件

1. 已安装Git（我们已确认您的系统上安装了 Git version 2.49.0.windows.1）
2. 拥有GitHub账号（如果没有，请先在[GitHub官网](https://github.com)注册）

## 步骤一：初始化Git仓库

在您的项目目录中执行以下命令，初始化Git仓库：

```bash
git init
```

## 步骤二：配置Git用户信息

设置您的Git用户名和邮箱，这些信息将出现在您的提交记录中：

```bash
git config user.name "您的GitHub用户名"
git config user.email "您的GitHub邮箱"
```

## 步骤三：暂存文件

使用`git add`命令将文件添加到暂存区：

```bash
git add .
```

## 步骤四：提交更改

使用`git commit`命令提交暂存的更改：

```bash
git commit -m "初始化个人门户网站项目"
```

## 步骤五：在GitHub上创建新仓库

1. 登录您的GitHub账号
2. 点击右上角的"+"图标，选择"New repository"
3. 输入仓库名称（例如：personal-website）
4. 选择仓库可见性（公开或私有）
5. 不要勾选"Initialize this repository with a README"（因为我们已经有README文件了）
6. 点击"Create repository"

## 步骤六：连接远程仓库

在GitHub创建仓库后，您会看到一个URL（HTTPS或SSH格式）。复制这个URL，然后在命令行中执行：

```bash
git remote add origin https://github.com/您的用户名/您的仓库名.git
```

## 步骤七：推送到GitHub

最后，将您的本地提交推送到GitHub：

```bash
git push -u origin master
```

如果您的默认分支名称是`main`而不是`master`，请使用：

```bash
git push -u origin main
```

## 可能遇到的问题及解决方法

### 1. 权限问题

如果出现权限错误，您可能需要：
- 使用SSH协议（需要配置SSH密钥）
- 或者使用个人访问令牌（PAT）代替密码

### 2. 默认分支名称不同

如果GitHub上的默认分支是`main`而本地是`master`，可以重命名本地分支：

```bash
git branch -m master main
git push -u origin main
```

### 3. 提交被拒绝

如果遇到"non-fast-forward"错误，可能需要先拉取远程仓库的变更：

```bash
git pull origin master --rebase
git push origin master
```

## 完整命令序列（供参考）

```bash
# 初始化仓库
git init

# 配置用户信息
git config user.name "您的GitHub用户名"
git config user.email "您的GitHub邮箱"

# 添加文件
git add .

# 提交更改
git commit -m "初始化个人门户网站项目"

# 连接远程仓库
git remote add origin https://github.com/您的用户名/您的仓库名.git

# 推送到GitHub
git push -u origin master
```

完成上述步骤后，您的个人门户网站项目就成功上传到GitHub了！您可以在GitHub上查看、管理和分享您的代码。