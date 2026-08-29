# WZW-计划安排（Daily Pass）

一个"每日票据"风格的每日计划网页：添加计划、设置结束时间、到点提醒、完成划线盖章、未完成可移到明天。

## 🚀 部署到 GitHub Pages（获得网址，多人可用）

### 方式一：网页上传（最简单，不需要命令行）

1. 注册并登录 [github.com](https://github.com)
2. 点右上角 **+** → **New repository**
   - Repository name 随意（如 `planner`）
   - 选 **Public**（公开）
   - 不要勾选 "Add a README file"
   - 点 **Create repository**
3. 在新页面点 **uploading an existing file**
4. 把本目录的 **`index.html`** 拖进去 → **Commit changes**
5. 进入 **Settings** → 左侧 **Pages**
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，文件夹选 **/(root)**
   - 点 **Save**
6. 等 1~2 分钟，访问：
   `https://你的用户名.github.io/仓库名/`

> 例：用户名 `wzw`，仓库名 `planner` → `https://wzw.github.io/planner/`

### 方式二：Git 命令行推送（可选）

```bash
git init
git add index.html
git commit -m "deploy planner"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```
推送后在仓库 Settings → Pages 里启用即可。

## 👥 多人使用说明

- 每个人访问网址后，**数据保存在自己浏览器的 localStorage** 里，**各人计划互不影响**
- 计划数据只在**本机浏览器**内，换电脑/清缓存会丢失 → 可定期用页面底部的「导出数据」备份
- 提醒为**浏览器内提醒**（页面横幅 + 标题闪烁 + 提示音），需要保持页面标签页打开
- 目前是**各自独立**的计划。如需**多人共享同一份计划**（协作编辑），GitHub Pages 纯静态做不到，需要额外的数据服务，请联系开发者。

## 📁 文件

| 文件 | 说明 |
|------|------|
| `index.html` | 主页面：本地双击可直接使用，也可部署到 GitHub Pages |

## ✨ 功能

- 按日期管理每日计划（前一天/今天/后一天切换）
- 计划可设置 开始（选填）/ 结束（到点提醒）时间
- 到结束时间未完成 → 浏览器内提醒（横幅 + 标题闪烁 + 提示音）
- 「已完成」按钮：划线 + 盖章动画
- 「未完成」按钮：文字变红，可询问是否移到明天的计划
- 数据导出 / 导入备份
