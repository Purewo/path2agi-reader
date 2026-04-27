# Path2AGI Reader | 知识星图阅读器

> ✨ **点点星光，也能点亮夜空**
> 
> 为 [Datawhale Path2AGI](https://github.com/datawhalechina/Path2AGI) 项目打造的优雅阅读界面，让跨学科AI知识更易触达。

![Path2AGI Reader](https://img.shields.io/badge/Path2AGI-Reader-cyan?style=flat-square)
![Articles](https://img.shields.io/badge/Articles-29-purple?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

## 🌟 项目特色

- **🎨 星空主题设计** - 深色沉浸式阅读体验，星空动画背景
- **📑 智能目录导航** - 左侧浮动目录，可收起/展开，支持三级标题
- **🔍 搜索与筛选** - 支持关键词搜索和7大分类胶囊筛选
- **📄 优雅分页** - 29个学科分页展示，每页15个卡片
- **📱 响应式布局** - 完美适配桌面端、平板和移动设备
- **⚡ 零依赖运行** - 纯静态HTML/JS，开箱即用

## 📚 收录学科 (29个)

### 🟣 数学与形式基础 (9个)
概率论与数理统计、线性代数、微积分与优化理论、信息论、逼近论、图论、拓扑与几何、逻辑学与形式推理、因果推断

### 🔵 计算与系统工程 (6个)
计算机科学、数值分析、信号处理、控制论、复杂性科学、AI计算硬件与并行计算

### 🩷 认知、生物与语言 (5个)
神经科学、认知科学、心理学、语言学、进化生物学

### 🟠 决策、交互与社会机制 (3个)
运筹学、博弈论、经济学

### 🟡 物理与哲学基础 (2个)
统计物理与能量模型、哲学

### 🔴 AI伦理与治理 (1个)
AI伦理

### 🟢 社会人文科学 (3个)
社会学、法律、人类学

## 🚀 快速开始

### 方式一：直接打开
1. 克隆或下载本项目
2. 双击 `index.html` 即可在浏览器中打开

### 方式二：本地服务器
```bash
# 使用 Python
python -m http.server 3000

# 或使用 Node.js
npx serve -l 3000

# 或使用 VS Code Live Server 插件
```

然后访问 `http://localhost:3000`

## 📖 使用指南

### 阅读文章
- 点击首页任意学科卡片进入阅读模式
- 点击左上角的 **📑 目录** 按钮显示/隐藏文章目录
- 点击目录项快速跳转到对应章节

### 筛选与搜索
- 使用顶部**胶囊导航**按分类筛选学科
- 使用**搜索框**输入关键词快速定位文章
- 支持按学科名称和编号搜索

### 分页浏览
- 默认每页显示15个学科（3排 × 5列）
- 使用底部**分页控件**翻页
- 切换页面自动滚动到顶部

## 🛠️ 技术栈

- **纯原生技术** - HTML5 + CSS3 + JavaScript (ES6+)
- **MathJax** - 数学公式渲染
- **Google Fonts** - Crimson Text + Space Mono 字体
- **零构建工具** - 无需webpack/vite，直接运行

## 📁 项目结构

```
Path2AGI-Reader/
├── index.html              # 主页面（核心代码）
├── path2agi-data.js        # 文章数据（29篇文章）
├── README.md               # 项目说明
└── LICENSE                 # MIT许可证
```

## 🤝 贡献指南

本项目是 [Datawhale Path2AGI](https://github.com/datawhalechina/Path2AGI) 的社区贡献。

如果你想帮助改进：
1. Fork 本仓库
2. 创建你的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交改动 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

## 📜 许可证

本项目采用 [MIT](LICENSE) 许可证开源。

文章内容来自 [Datawhale Path2AGI](https://github.com/datawhalechina/Path2AGI)，遵循原项目许可证。

## 🙏 致谢

- [Datawhale](https://datawhale.club/) - 开源AI学习社区
- [Path2AGI 原项目](https://github.com/datawhalechina/Path2AGI) - 跨学科AI知识体系
- 所有贡献者和学习者

---

<div align="center">

**让知识触手可及，让学习成为享受**

⭐ 如果这个项目对你有帮助，欢迎点个 Star

</div>
