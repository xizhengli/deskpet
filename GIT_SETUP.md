# Git 版本控制配置指南

## 安装 Git

如果您还没有安装 Git，请按以下步骤安装：

### Windows
1. 访问 https://git-scm.com/download/win
2. 下载并安装 Git for Windows
3. 安装时建议选择：
   - "Git from the command line and also from 3rd-party software"
   - "Use the native Windows Secure Channel library"
   - "Checkout Windows-style, commit Unix-style line endings"
   - "Use Windows' default console window"

### macOS
```bash
# 使用 Homebrew 安装
brew install git

# 或从官网下载
# https://git-scm.com/download/mac
```

### Linux
```bash
# Ubuntu/Debian
sudo apt install git

# Fedora
sudo dnf install git
```

## 验证安装

安装完成后，打开新的终端窗口验证：

```bash
git --version
```

应该显示类似：`git version 2.xx.x`

---

## 配置 Git

### 1. 配置用户名和邮箱

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 2. 查看配置

```bash
git config --list
```

---

## 初始化本地仓库

安装 Git 后，按以下步骤初始化本项目：

### 方法一：全新初始化

```bash
cd "d:\Program Files\desktoppat"

# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 第一次提交
git commit -m "Initial commit: 项目初始化和基础依赖安装"

# 添加远程仓库
git remote add origin https://github.com/xizhengli/deskpet.git

# 验证远程仓库
git remote -v

# 推送到远程仓库
git push -u origin main
```

### 方法二：克隆远程仓库（推荐）

如果远程仓库已有内容，建议先克隆：

```bash
# 先备份当前目录
cd "d:\Program Files"
xcopy desktoppat desktoppat_backup /E /I

# 删除原目录
rmdir /s desktoppat

# 克隆远程仓库
git clone https://github.com/xizhengli/deskpet.git

# 将备份文件复制回（如果需要）
```

---

## 常用 Git 命令

### 日常操作

```bash
# 查看状态
git status

# 添加文件
git add .
git add <filename>

# 提交
git commit -m "描述本次修改"

# 查看提交历史
git log --oneline

# 推送
git push

# 拉取更新
git pull
```

### 分支操作

```bash
# 查看所有分支
git branch -a

# 创建新分支
git branch <branch-name>

# 切换分支
git checkout <branch-name>

# 创建并切换
git checkout -b <branch-name>

# 合并分支
git merge <branch-name>

# 删除分支
git branch -d <branch-name>
```

---

## 开发工作流建议

### 1. 开始新功能开发

```bash
# 确保主分支是最新的
git checkout main
git pull

# 创建功能分支
git checkout -b feature/<feature-name>
```

### 2. 开发过程中

```bash
# 频繁提交小的改动
git add .
git commit -m "feat: 添加某某功能"
```

### 3. 完成开发

```bash
# 切换到主分支并更新
git checkout main
git pull

# 合并功能分支
git merge feature/<feature-name>

# 推送
git push

# 删除已合并的分支（可选）
git branch -d feature/<feature-name>
```

---

## 提交信息规范

建议使用约定式提交规范：

| 类型 | 描述 |
|------|------|
| feat | 新功能 |
| fix | 修复 bug |
| docs | 文档更新 |
| style | 代码格式（不影响功能） |
| refactor | 重构代码 |
| perf | 性能优化 |
| test | 添加/修改测试 |
| chore | 构建/工具相关 |

**示例**：
```bash
git commit -m "feat: 添加宠物拖拽功能"
git commit -m "fix: 修复 IPC 通信问题"
git commit -m "docs: 更新开发任务列表"
```

---

## 远程仓库配置

### 当前远程仓库

- **URL**: `https://github.com/xizhengli/deskpet.git`
- **别名**: `origin`

### 常用远程命令

```bash
# 添加远程仓库
git remote add origin <url>

# 修改远程仓库地址
git remote set-url origin <new-url>

# 查看远程仓库
git remote -v

# 重命名远程仓库
git remote rename <old-name> <new-name>

# 删除远程仓库
git remote remove <name>
```

---

## 安装 Git 后的快速开始

安装 Git 后，在终端中执行以下命令完成初始化：

```powershell
# 进入项目目录
cd "d:\Program Files\desktoppat"

# 初始化仓库
git init

# 配置用户名邮箱（如果还没配置）
git config user.name "Your Name"
git config user.email "your.email@example.com"

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: 项目框架搭建"

# 添加远程仓库
git remote add origin https://github.com/xizhengli/deskpet.git

# 推送到 GitHub（需要 GitHub 授权）
git branch -M main
git push -u origin main
```

---

## GitHub 认证

如果推送到 GitHub 时需要认证，请使用以下方法之一：

### 方法一：个人访问令牌（推荐）

1. 登录 GitHub
2. 点击头像 → Settings → Developer settings → Personal access tokens
3. 生成新令牌，勾选 `repo` 权限
4. 推送时使用令牌作为密码

### 方法二：GitHub CLI

```powershell
# 安装 GitHub CLI（需要先安装）
winget install GitHub.cli

# 登录
gh auth login

# 然后正常推送
git push
```

### 方法三：SSH 密钥

```powershell
# 生成 SSH 密钥
ssh-keygen -t ed25519 -C "your.email@example.com"

# 启动 SSH 代理
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 将公钥添加到 GitHub
# 复制 ~/.ssh/id_ed25519.pub 的内容
# GitHub → Settings → SSH and GPG keys → New SSH key

# 使用 SSH 地址推送
git remote set-url origin git@github.com:xizhengli/deskpet.git
git push
```

---

## 下一步

安装 Git 后，请执行以下操作：

1. 打开新的终端窗口
2. 运行 `git --version` 验证安装
3. 配置用户名和邮箱
4. 初始化 Git 仓库
5. 提交初始代码
6. 推送到远程仓库

完成后告诉我，我会继续执行任务2（项目结构搭建）。
