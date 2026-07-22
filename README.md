# 倒计时 - Days Matter

一个功能全面、高度自定义的倒计时 Web 应用，参考 Days Matter 设计，支持自定义背景、小组件和多种主题。

## ✨ 功能特性

### 🎯 核心功能
- **倒计时管理**：创建、编辑、删除倒计时事件
- **实时倒计时**：天、时、分、秒实时更新
- **事件分类**：工作、学习、生活、娱乐、重要、节日、生日、纪念日、考试、旅行
- **状态管理**：进行中、已完成、已到期

### 🎨 高度自定义
- **背景板自定义**：
  - 10种预设渐变背景
  - 5种纯色背景
  - 支持上传自定义图片作为背景
- **主题系统**：
  - 深色主题（默认）
  - 浅色主题
  - 蓝色主题
  - 绿色主题

### 📱 系统小组件
- **时钟组件**：实时时钟显示
- **日历组件**：交互式日历，支持月份切换
- **每日一言**：随机励志名言

### 💾 数据管理
- **本地存储**：数据自动保存到浏览器
- **导入/导出**：支持 JSON 格式数据备份
- **数据清除**：一键清除所有数据

## 🚀 快速开始

### 本地运行
1. 克隆项目
   ```bash
   git clone https://github.com/your-username/countdown-app.git
   cd countdown-app
   ```

2. 启动本地服务器
   ```bash
   # 使用 Python
   python3 -m http.server 8080
   
   # 或使用 Node.js
   npx serve
   
   # 或使用 PHP
   php -S localhost:8080
   ```

3. 打开浏览器访问 `http://localhost:8080`

## 🌐 部署到 GitHub Pages

### 方法一：手动部署
1. 在 GitHub 上创建新仓库
2. 将代码推送到仓库
3. 在仓库设置中启用 GitHub Pages
4. 选择 `main` 分支作为源

### 方法二：使用 GitHub Actions（推荐）
项目包含自动部署配置，推送到 `main` 分支后会自动部署。

### 部署步骤：
1. Fork 或克隆此仓库
2. 在 GitHub 上创建新仓库
3. 推送代码：
   ```bash
   git remote set-url origin https://github.com/your-username/countdown-app.git
   git push -u origin main
   ```
4. 在仓库的 Settings → Pages 中启用 GitHub Pages
5. 访问 `https://your-username.github.io/countdown-app/`

## 📁 项目结构

```
countdown-app/
├── index.html          # 主 HTML 文件（包含所有功能）
├── README.md           # 项目说明文档
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions 自动部署配置
```

## 🛠️ 技术栈

- **前端**：HTML5 + CSS3 + JavaScript (ES6+)
- **存储**：LocalStorage
- **部署**：GitHub Pages
- **样式**：CSS 变量、Flexbox、Grid 布局
- **动画**：CSS 过渡和变换

## 📱 响应式设计

应用完全响应式，支持：
- 桌面端（1200px+）
- 平板端（768px - 1199px）
- 移动端（< 768px）

## 🎯 使用指南

### 创建倒计时
1. 点击右上角 "+ 新建倒计时"
2. 填写倒计时名称和目标日期
3. 选择分类和背景
4. 点击"创建"按钮

### 管理倒计时
- **编辑**：点击倒计时卡片上的编辑按钮
- **删除**：点击删除按钮（需确认）
- **完成**：点击完成按钮标记为已完成

### 自定义设置
1. 点击右上角 "设置" 按钮
2. 切换主题
3. 显示/隐藏小组件
4. 导入/导出数据

## 🔧 自定义开发

### 添加新背景
在 `index.html` 的 `defaultBackgrounds` 数组中添加：
```javascript
{ id: 'new-bg', type: 'gradient', value: 'linear-gradient(135deg, #color1 0%, #color2 100%)' }
```

### 添加新小组件
1. 在 HTML 中添加组件结构
2. 在 CSS 中添加样式
3. 在 JavaScript 中添加逻辑

## 📝 更新日志

### v1.0.0
- ✅ 基础倒计时功能
- ✅ 背景自定义
- ✅ 小组件系统
- ✅ 主题切换
- ✅ 数据导入/导出
- ✅ 响应式设计

## 📄 许可证

MIT License - 可自由使用和修改

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

**享受倒计时的乐趣！** ⏰✨