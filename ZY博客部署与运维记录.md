## ZY 博客部署与运维记录

### 项目概况

将一个 Flask 博客从腾讯云服务器原封不动复刻到本地，建立 GitHub 工作流，并重新设计了 UI。

**技术栈：** Flask + Nginx + GitHub，文章以 JSON 文件存储

**服务器：** 腾讯云轻量应用服务器 2核2G，Ubuntu 22.04，IP `49.235.118.22`

---

### 一、本地复刻

通过 SFTP（paramiko）从服务器下载整个 `/root/blog` 目录到本地 `D:\zy\blog\`。

唯一改动：`app.py` 中的 `BASE_DIR` 从硬编码 `/root/blog` 改为自动获取脚本所在目录：

```python
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
```

本地启动命令：`python D:\zy\blog\app.py`，访问 http://127.0.0.1:5000

---

### 二、GitHub 工作流

#### 仓库信息

- 地址：`git@github.com:laoshuang/blog.git`
- 权限：Private
- 本地用户名：laoshuang，SSH Key 已配置

#### 服务器 Deploy Key

在服务器上生成了 ed25519 SSH Key，以 Deploy Key（只读）方式添加到 GitHub 仓库。

#### 更新流程

**方式一：本地一键脚本**（双击 `D:\zy\blog\deploy.bat`）

自动执行：本地 git add → commit → push → SSH 到服务器 pull + 重启

**方式二：手动操作**

```bash
# 本地
cd D:\zy\blog
git add -A
git commit -m "更新说明"
git push origin master

# 服务器（SSH 登录后执行）
blog-update
```

#### 服务器端 blog-update 脚本

位于 `/usr/local/bin/blog-update`，内容为：

```bash
#!/bin/bash
cd /root/blog
git checkout -- .                          # 丢弃 BASE_DIR 本地修改，避免冲突
git pull origin master                     # 拉取最新代码
sed -i "s|os.path.dirname(...)|'/root/blog'|" app.py  # 恢复服务器路径
systemctl restart blog                     # 重启服务
```

> 注意：每次 pull 后需要用 sed 把 `BASE_DIR` 改回 `/root/blog`，脚本已自动处理。

---

### 三、UI 重新设计

从蓝色圆角卡片风格改为绿色杂志风排版：

| 项目 | 旧版 | 新版 |
|------|------|------|
| 主色调 | #4361ee（蓝） | #10b981（绿） |
| 背景色 | #f8f9fa（冷灰） | #faf9f6（暖米） |
| 卡片风格 | 圆角 + 阴影 | 直角 + 左侧绿色竖线 |
| 标签 | 实心蓝底 | 绿色描边 |
| 网站名 | 喜欢牛牛的博客 | ZY的博客 |

所有 HTML 结构、路由、JS 逻辑不变，仅改 CSS 样式。

---

### 四、账号与配置

| 项目 | 值 |
|------|------|
| 博客后台账号 | `a` |
| 博客后台密码 | `a` |
| 登录状态 | 持久化 365 天（cookie 不随浏览器关闭消失） |
| 后台入口 | 导航栏「后台」按钮，指向 `/admin` |

未登录访问后台会自动跳转到登录页，登录后直接进入后台。

---

### 五、目录结构

```
D:\zy\blog\                     # 本地目录
├── app.py                      # Flask 主程序
├── deploy.bat                  # 本地一键推送脚本
├── articles/                   # 文章 JSON 文件
├── static/images/              # 图片资源
├── templates/                  # HTML 模板
│   ├── home.html               # 首页
│   ├── article.html            # 文章详情
│   ├── login.html              # 登录页
│   ├── admin.html              # 后台管理
│   └── editor.html             # 编辑器
└── _server_config/             # 服务器配置参考（不入 git）
    ├── mysite                  # Nginx 配置
    └── blog.service            # systemd 服务配置
```

---

### 六、常用命令速查

```bash
# === 本地 ===
python D:\zy\blog\app.py                    # 启动本地网站
D:\zy\blog\deploy.bat                       # 一键推送到服务器

# === 服务器 ===
blog-update                                 # 一键拉取 + 重启
systemctl status blog                       # 查看服务状态
systemctl restart blog                      # 重启服务
journalctl -u blog -n 50 --no-pager         # 查看日志
nginx -t                                    # 测试 Nginx 配置

# === 备份 ===
tar -czf ~/blog-backup-$(date +%Y%m%d).tar.gz /root/blog
```
