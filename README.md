# VectorSpace Explorer

一个基于 Three.js 的 3D 可视化项目集合，包含语义向量空间探索器和 3D 水族箱模拟。

## 📖 项目简介

VectorSpace Explorer 是一个交互式的 3D 可视化项目，主要包含两个核心应用：

- **3D 语义向量空间可视化**：探索和可视化词语在向量空间中的分布关系
- **3D 水族箱模拟**：逼真的水族箱环境，包含智能鱼类 AI 和物理模拟

## 🎯 功能特性

### 3D 语义向量空间可视化

- 🎯 **交互式词语向量可视化** - 在 3D 空间中展示词语向量
- 🎮 **第一视角漫游模式** - 按 `F` 键进入第一人称视角，自动探索相似词语
- 🌀 **向量闲逛功能** - 按 `W` 键启动查询向量在空间中自由漫游
- 📊 **余弦相似度计算** - 实时计算并显示词语间的相似度
- 🔗 **动态连接线** - 可视化词语之间的语义关系
- ✨ **粒子效果** - 流畅的过渡动画效果
- 🎨 **星空背景** - 沉浸式的视觉体验

### 3D 水族箱模拟

- 🐟 **智能鱼类 AI** - 三种不同类型的鱼：
  - 群游鱼（School Fish）- 使用 Boids 算法实现群体行为
  - 独行鱼（Solo Fish）- 基于 Perlin 噪声的独立游动
  - 底栖鱼（Bottom Fish）- 贴近底部游动的特殊行为
- 🌊 **动态水面效果** - 使用 Gerstner 波算法实现逼真的水面波动
- 🌿 **摆动水草系统** - 基于着色器的实时摆动动画
- 🍽️ **交互式投食系统** - 点击水面投食，观察鱼类的觅食行为
- 💡 **焦散光效果** - 模拟光线在水中的折射效果
- 🎨 **可调节画质** - 支持高/低画质切换，自动性能优化
- ✨ **物理模拟** - 食物重力、水流扰动等物理效果

## 📁 项目结构

```
VectorSpace-Explorer/
├── claude/
│   └── vector_space_visualization.html  # 3D 语义向量空间可视化（Claude版本）
├── claude1/
│   └── aquarium.html                    # 3D 水族箱模拟（Claude版本）
├── kimi/
│   └── vector-space-visualization.html  # 向量空间可视化（Kimi版本）
├── kimi1/
│   └── aquarium.html                    # 水族箱模拟（Kimi版本）
└── README.md                            # 项目说明文档
```

## 🚀 快速开始

### 环境要求

- 现代浏览器（Chrome/Edge 90+, Firefox 88+, Safari 14+）
- 支持 WebGL 2.0
- 支持 ES6 模块

### 使用方法

1. **克隆项目**
   ```bash
   git clone git@github.com:qwwzdyj/VectorSpace-Explorer.git
   cd VectorSpace-Explorer
   ```

2. **运行项目**
   - 直接在浏览器中打开对应的 HTML 文件
   - 或使用本地服务器（推荐）：
     ```bash
     # 使用 Python
     python -m http.server 8000
     
     # 使用 Node.js
     npx http-server
     ```
   - 然后访问 `http://localhost:8000`

### 向量空间可视化操作指南

1. 打开 `claude/vector_space_visualization.html` 或 `kimi/vector-space-visualization.html`
2. 点击右侧控制面板中的词语按钮选择查询词
3. 观察词语在 3D 空间中的位置和连接关系
4. 按 `F` 键进入第一视角模式：
   - 使用 `W/A/S/D` 手动移动
   - 移动鼠标控制视角
   - 自动模式会在 2 秒无操作后启动
5. 按 `W` 键启动向量闲逛模式，观察查询向量在空间中的漫游

### 水族箱模拟操作指南

1. 打开 `claude1/aquarium.html` 或 `kimi1/aquarium.html`
2. **交互操作**：
   - 🖱️ 拖拽鼠标：旋转视角
   - 🔍 滚轮：缩放视角
   - 👆 点击水面：投食
3. **观察鱼类行为**：
   - 群游鱼会形成鱼群集体游动
   - 独行鱼独立游动，路径更随机
   - 底栖鱼贴近底部，避开强光
4. 点击右下角按钮切换高/低画质

## 🛠️ 技术栈

- **Three.js** - 3D 图形渲染引擎
- **WebGL** - 硬件加速的 3D 渲染
- **GLSL Shaders** - 自定义着色器实现水面、水草等效果
- **ES6 Modules** - 现代 JavaScript 模块化
- **Boids 算法** - 群体行为模拟
- **Perlin 噪声** - 自然随机运动
- **Gerstner 波** - 水面波动算法

## 🎨 核心算法

### 向量空间可视化
- **余弦相似度**：计算词语向量间的语义相似度
- **3D 空间映射**：将高维向量映射到 3D 可视化空间
- **自动导航**：基于相似度的智能路径规划

### 水族箱模拟
- **Boids 算法**：实现鱼群的分离、对齐、凝聚行为
- **Gerstner 波**：生成逼真的水面波动效果
- **物理模拟**：重力、浮力、水流扰动

## 📝 开发说明

项目使用纯前端技术，无需构建工具，直接打开 HTML 文件即可运行。

### 文件说明

- `claude/` 和 `kimi/` 目录包含不同版本的实现
- 每个 HTML 文件都是独立的，包含完整的代码
- 使用 CDN 加载 Three.js，无需本地安装依赖

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 👤 作者

qwwzdyj

## 🔗 相关链接

- [Three.js 官方文档](https://threejs.org/)
- [WebGL 教程](https://webglfundamentals.org/)

---

⭐ 如果这个项目对你有帮助，请给个 Star！
