# Knowledge Graph Visualizer

一个从文本内容生成交互式知识图谱可视化的 Claude Code Skill。

## 功能特点

- 📊 **智能实体提取** - 自动从文本中提取人物、组织、概念等实体
- 🔗 **关系识别** - 识别实体之间的关系
- 🎨 **科技感界面** - 未来科技风格，深蓝/紫色霓虹配色
- 🌐 **中英文双语** - 支持中文/英文界面切换
- 🔍 **交互功能** - 缩放、拖拽、搜索、节点详情
- 📱 **响应式设计** - 支持不同屏幕尺寸

## 触发方式

当你说以下内容时会自动触发：

- "生成知识图谱" / "knowledge graph"
- "可视化知识" / "visualize knowledge"
- "创建图谱" / "create graph"
- "知识网络" / "knowledge network"
- "科技感" + "图谱"
- 上传 .txt / .md 文件并要求可视化

## 使用方法

### 1. 安装 Skill

```bash
# 方式一：使用 Claude Code 命令安装
claude skill install https://github.com/YOUR_USERNAME/knowledge-graph-visualizer

# 方式二：手动安装
# 1. 克隆仓库到本地
git clone https://github.com/YOUR_USERNAME/knowledge-graph-visualizer.git

# 2. 复制到 Claude Code skills 目录
# Windows:
cp -r knowledge-graph-visualizer "$HOME/.claude/skills/"
# macOS/Linux:
cp -r knowledge-graph-visualizer ~/.claude/skills/
```

### 2. 使用 Skill

安装完成后，直接告诉 Claude：

```
帮我根据这段文本生成一个知识图谱：
马化腾是腾讯公司的创始人。腾讯成立于1998年。腾讯开发了微信和QQ。
```

或者上传文件：

```
把这个文件的内容生成知识图谱
```

## 示例

### 输入文本
```
马化腾是腾讯公司的创始人，腾讯成立于1998年。腾讯还开发了微信和QQ两款产品。
马云创立了阿里巴巴集团，主要业务包括淘宝和天猫。刘强东是京东的创始人。
```

### 生成的图谱

- **节点**: 马化腾、腾讯、微信、QQ、马云、阿里巴巴、淘宝、天猫、刘强东、京东
- **关系**: 创立、开发、旗下

## 界面预览

![Knowledge Graph](preview.png)

## 技术栈

- D3.js - 图谱可视化
- 纯原生 JavaScript - 无框架依赖
- CSS3 动画效果

## License

MIT
