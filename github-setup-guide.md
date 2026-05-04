# Windows 11 下 GitHub 配置完整指南

这是一份适合全新 Windows 11 开发机的 GitHub 配置流程文档。

文档里的敏感信息都已经移除，请把占位符替换成你自己的内容。

## 适用范围

本指南包含：

- Git for Windows 安装
- Git 全局配置
- GitHub SSH 认证配置
- GitHub SSH 提交签名配置
- GitHub `Verified` 验证

本指南不包含：

- Gitee
- GPG 签名
- Docker / WSL

## 建议目录

- Git 安装目录：`C:\Dev\Git`
- SSH key 默认目录：`C:\Users\<你的 Windows 用户名>\.ssh`

## 一、安装 Git for Windows

官方下载地址：

- <https://git-scm.com/install/windows>

建议下载：

- `Git for Windows x64 Setup`

安装器建议这样选：

1. 默认编辑器
   - `Use Visual Studio Code as Git's default editor`

2. 新仓库默认分支名
   - `Override the default branch name for new repositories`
   - 值填：`main`

3. PATH 方式
   - `Git from the command line and also from 3rd-party software`

4. SSH 执行程序
   - `Use bundled OpenSSH`

5. HTTPS 传输后端
   - `Use the native Windows Secure Channel library`

6. 换行符处理
   - `Checkout as-is, commit Unix-style line endings`

7. Git Bash 终端模拟器
   - `Use MinTTY`

8. `git pull` 默认行为
   - `Fast-forward or merge`

9. 凭据管理器
   - `Git Credential Manager`

10. 额外选项
   - 勾选 `Enable file system caching`
   - 不勾选 `Enable symbolic links`

## 二、验证 Git 是否安装成功

安装完成后，重新打开一个 PowerShell，执行：

```powershell
git --version
where.exe git
```

预期结果：

- 能看到 Git 版本号
- 路径类似：

```text
C:\Dev\Git\cmd\git.exe
```

## 三、配置 Git 全局设置

执行：

```powershell
git config --global user.name "<你的 GitHub 显示名称>"
git config --global user.email "<你的 GitHub 已验证邮箱>"
git config --global init.defaultBranch main
git config --global core.autocrlf input
git config --global core.editor "code --wait"
git config --global fetch.prune true
```

可选检查：

```powershell
git config --global --list
```

建议看到类似：

```text
user.name=<你的 GitHub 显示名称>
user.email=<你的 GitHub 已验证邮箱>
init.defaultbranch=main
core.autocrlf=input
core.editor=code --wait
fetch.prune=true
```

说明：

- `user.email` 最好使用 GitHub 账号里已经验证过的邮箱
- `core.autocrlf=input` 比较适合前端、Node、Docker、跨平台项目

## 四、生成 GitHub SSH 认证用的密钥

执行：

```powershell
ssh-keygen -t ed25519 -C "<你的 GitHub 已验证邮箱>"
```

看到提示后：

- 保存位置：直接回车，使用默认路径
- passphrase：可设置，也可以先留空

默认会生成两个文件：

- 私钥：`C:\Users\<你的 Windows 用户名>\.ssh\id_ed25519`
- 公钥：`C:\Users\<你的 Windows 用户名>\.ssh\id_ed25519.pub`

查看公钥：

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub
```

复制公钥到剪贴板：

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub | Set-Clipboard
```

## 五、把 SSH 公钥添加到 GitHub 作为认证 Key

进入 GitHub：

1. 打开 `Settings`
2. 进入 `SSH and GPG keys`
3. 点击 `New SSH key`
4. `Title` 可以写：
   - `Win11-Dev-PC Auth`
5. `Key type` 选择：
   - `Authentication Key`
6. 粘贴 `id_ed25519.pub` 的内容
7. 保存

## 六、测试 GitHub SSH 认证是否成功

执行：

```powershell
ssh -T git@github.com
```

第一次可能会提示是否信任 GitHub 主机，输入：

```text
yes
```

预期结果类似：

```text
Hi <你的 GitHub 用户名>! You've successfully authenticated, but GitHub does not provide shell access.
```

这表示 SSH 认证已经通了。

## 七、开启 GitHub 的 SSH 提交签名

GitHub 支持使用 SSH key 进行 commit 签名。  
如果你已经用 SSH 做 GitHub 认证，这条路通常比 GPG 更省事。

### 7.1 把同一把 SSH 公钥再次添加到 GitHub，作为 Signing Key

进入 GitHub：

1. 打开 `Settings`
2. 进入 `SSH and GPG keys`
3. 点击 `New SSH key`
4. `Title` 可以写：
   - `Win11-Dev-PC Signing`
5. `Key type` 选择：
   - `Signing Key`
6. 再次粘贴同一个 `id_ed25519.pub` 内容
7. 保存

注意：

- 同一把公钥可以在 GitHub 里添加两次：
  - 一次作为 `Authentication Key`
  - 一次作为 `Signing Key`

## 八、配置 Git 使用 SSH 进行提交签名

执行：

```powershell
git config --global gpg.format ssh
git config --global user.signingkey "C:/Users/<你的 Windows 用户名>/.ssh/id_ed25519.pub"
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

检查配置：

```powershell
git config --global --list
```

应当能看到类似：

```text
gpg.format=ssh
user.signingkey=C:/Users/<你的 Windows 用户名>/.ssh/id_ed25519.pub
commit.gpgsign=true
tag.gpgsign=true
```

## 九、创建本地测试仓库

创建一个测试目录：

```powershell
mkdir D:\Projects\git-sign-test
cd D:\Projects\git-sign-test
git init
```

创建一个空提交：

```powershell
git commit --allow-empty -m "test: ssh signed commit"
```

如果想看原始 commit 对象内容，可以执行：

```powershell
git cat-file -p HEAD
```

如果提交已经签名，输出里会包含类似：

```text
gpgsig -----BEGIN SSH SIGNATURE-----
...
-----END SSH SIGNATURE-----
```

这就说明 commit 已经带上 SSH 签名了。

## 十、可选：配置本地 SSH 签名验证

GitHub 显示 `Verified` 不依赖这一步。  
这一步只是为了让你本地执行下面这类命令时也能看到完整验签信息：

```powershell
git log --show-signature -1
```

创建本地允许签名者文件：

```powershell
$pub = Get-Content $HOME\.ssh\id_ed25519.pub
"<你的 GitHub 已验证邮箱> $pub" | Set-Content $HOME\.ssh\allowed_signers
git config --global gpg.ssh.allowedSignersFile "C:/Users/<你的 Windows 用户名>/.ssh/allowed_signers"
```

然后测试：

```powershell
git log --show-signature -1
```

说明：

- 这一步对 GitHub `Verified` 不是必须
- 只是为了让本地也能验证 SSH 签名

## 十一、把测试仓库推到 GitHub

先在 GitHub 上新建一个空仓库，比如：

- `git-sign-test`

然后在本地执行：

```powershell
git remote add origin git@github.com:<你的 GitHub 用户名>/git-sign-test.git
git push -u origin main
```

推送后打开 GitHub 仓库页面，检查这条 commit。

预期结果：

- 该提交显示绿色 `Verified`
- 详情里能看到 SSH Key Fingerprint

## 十二、日常使用说明

完成以上配置后：

- 使用 SSH 地址克隆仓库：

```powershell
git clone git@github.com:<你的 GitHub 用户名>/<仓库名>.git
```

- 新的 commit 会自动签名
- 新的 tag 会自动签名
- GitHub 上会显示 `Verified`

## 十三、快速检查清单

- Git 已安装成功
- `git --version` 正常
- `where.exe git` 指向 `C:\Dev\Git\cmd\git.exe`
- Git 已配置 GitHub 已验证邮箱
- GitHub 已添加认证用 SSH key
- `ssh -T git@github.com` 测试成功
- GitHub 已添加同一把公钥作为 `Signing Key`
- `gpg.format=ssh` 已配置
- `commit.gpgsign=true` 已配置
- 测试 commit 已包含 SSH 签名
- 推送到 GitHub 后显示 `Verified`

## 十四、常见问题

### 1. `fatal: not a git repository`

说明你当前所在目录不是 Git 仓库。  
先进入项目目录，或者先执行 `git init`。

### 2. `ssh -T git@github.com` 失败

检查：

- 公钥是否已经加到 GitHub
- 私钥是否存在于 `C:\Users\<你的 Windows 用户名>\.ssh`
- 是否使用了正确的 key

### 3. `git log --show-signature -1` 提示缺少 `allowedSignersFile`

这不代表 commit 没有签名。  
它只表示本地 SSH 签名验证名单还没配。

如果需要本地验签，按第十节操作即可。

### 4. GitHub 没显示 `Verified`

优先检查：

- 该 commit 是否是在开启签名之后新生成的
- 同一把公钥是否已经作为 `Signing Key` 添加到 GitHub
- commit 使用的邮箱是否和 GitHub 已验证邮箱一致

