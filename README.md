# 机器之外 · 刘忆佳的劳动纪实

《劳动教育》课程过程性成果主页。记录三次劳动：

1. 前置课时：观看《奇迹·笨小孩》，完成 573 字观影总结。
2. 中间课时：用 Pandas 清洗《上海餐饮数据.csv》，完成 96,399 → 64,028 行的清洗。
3. 后续课时：把观影总结、数据清洗和建站过程整理成个人劳动主题主页。

## 页面结构

```text
.
├── index.html                    首页
├── about.html                    关于
├── posts/
│   ├── viewing-summary.html      观影总结
│   ├── python-cleaning.html      数据清洗劳动
│   └── building-this-site.html   建站记录
├── assets/
│   ├── css/site.css              全站样式
│   ├── js/site.js                移动端导航与阅读进度
│   └── img/favicon.svg           站点图标
├── .nojekyll                     GitHub Pages 不作 Jekyll 处理
└── README.md
```

站点为纯静态 HTML/CSS，无数据库、无构建步骤，可直接托管在 GitHub Pages、Gitee Pages 或任意静态服务器。

## 本地预览

在站点根目录运行：

```bash
python -m http.server 8000
```

浏览器打开 `http://localhost:8000`。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个空仓库，例如 `labor-notes`。
2. 在站点根目录执行：

```bash
git init
git add .
git commit -m "劳动教育：个人劳动纪实主页"
git branch -M main
git remote add origin https://github.com/<你的用户名>/labor-notes.git
git push -u origin main
```

3. 打开仓库的 **Settings → Pages**，在 **Build and deployment** 中选择：
   - Source：`Deploy from a branch`
   - Branch：`main`，目录 `/ (root)`
4. 保存后等待一两分钟，访问 `https://<你的用户名>.github.io/labor-notes/`。

如果使用 Linux 虚拟机或服务器，先安装 git：

```bash
sudo apt update
sudo apt install -y git
```

其余命令相同。也可以先在 Linux 中 `git clone` 仓库，再复制本目录内容后提交推送。

## 隐私说明

公开页面只保留姓名、班级和课程相关内容。学号、手机号等个人信息只出现在提交给老师的作业文档中，不放入公开仓库与公开页面。

## 内容来源

- 观影总结：提交版 DOCX / PDF
- 数据清洗：`data_cleaning.py` 及其输出文件
- 清洗报告：`Python数据清洗_劳动对比报告.docx`

页面中的行数、重复数、伪缺失数等均来自实际运行结果。
