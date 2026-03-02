# 论文排版与引注工具 V2

一个本地可运行的单文件工具，面向论文写作与排版场景，支持：

- Markdown / WYSIWYG 双模式编辑
- 实时预览（含脚注、公式、参考文献）
- DOI 批量导入文献（CrossRef）
- 行内引用与文末参考文献联动
- AI 辅助改写（支持局部修改与全文修改）
- Word 导出、打印 PDF、JSON 导入导出
- 移动端抽屉布局 + 深色/浅色/跟随系统主题

---

## 1. 快速开始

### 方式 A：直接打开

双击 `paper-formatter-v2.html` 即可使用。

### 方式 B：本地服务（推荐）

在当前目录打开终端后执行：

```powershell
python -m http.server 8080
```

然后访问：

`http://localhost:8080/paper-formatter-v2.html`

---

## 2. AI 功能使用说明

本工具的 AI 不依赖 GitHub，它依赖你配置的 **OpenAI 兼容 API**。

### 配置步骤

1. 打开右侧 AI 面板，点击齿轮 `⚙️`
2. 填写：
   - `API Endpoint`
   - `Model Name`
   - `API Key`
3. 点击“测试连接”
4. 点击“保存配置”

### 预设

已内置常见预设：

- OpenAI
- DeepSeek
- 月之暗面（Kimi）

### 局部修改（推荐）

1. 先在编辑器中选中要改的文字
2. 在 AI 输入框输入指令（如“润色这段”）
3. AI 回复后点“替换选中部分”

不选中文本时，默认进入全文模式。

---

## 3. 常用终端命令（工具内）

- `help`：查看命令
- `refs`：列出文献
- `check`：运行规范检查
- `theme dark|light|system`：切换主题
- `save`：手动保存状态
- `export`：导出 Word

---

## 4. 数据保存与恢复

- 自动保存：编辑过程中自动写入浏览器 `localStorage`
- JSON 备份：
  - `导出 JSON`：保存完整状态
  - `导入 JSON`：恢复完整状态

---

## 5. GitHub 仓库创建与推送（无 gh CLI 版）

你当前环境没有安装 `gh`（GitHub CLI），可以用网页 + git 命令完成：

### 步骤 1：在 GitHub 网页创建仓库

1. 打开 GitHub，点击 `New repository`
2. 仓库名建议：`paper-formatter-v2`
3. 不要勾选初始化 README（本地已有）
4. 创建仓库

### 步骤 2：本地关联远程

把下面的 `<你的用户名>` 和 `<你的仓库名>` 换成真实值：

```powershell
git remote add origin https://github.com/<你的用户名>/<你的仓库名>.git
```

如果已经有 `origin`，先改地址：

```powershell
git remote set-url origin https://github.com/<你的用户名>/<你的仓库名>.git
```

### 步骤 3：提交并推送

```powershell
git add .
git commit -m "feat: improve paper formatter v2 usability and AI editing flow"
git branch -M main
git push -u origin main
```

---

## 6. 常见问题

### AI 无法使用

常见原因：

- API Key 未填写
- Endpoint 或 Model 不匹配
- 额度不足或网络不可达

先在设置里点“测试连接”排查。

### 打印只显示部分内容

请使用工具内“打印 PDF”按钮，打印样式已针对预览区做过处理。

### DOI 导入失败

- 检查 DOI 格式是否正确
- 网络是否可访问 CrossRef
- 批量导入时注意分隔符（换行/空格/逗号均可）

---

## 7. 文件说明

- `paper-formatter-v2.html`：主程序（单文件）
- `README.md`：项目说明文档

