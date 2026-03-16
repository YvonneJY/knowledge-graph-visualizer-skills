# Knowledge Graph Visualizer

A skill for generating interactive, tech-styled knowledge graph visualizations from text content.

## When to Trigger

Use this skill when the user wants to:
- Create a knowledge graph visualization from text or documents
- Build an interactive network diagram showing relationships between concepts
- Visualize entities and their connections from input content
- Generate a "tech-styled" or "futuristic" knowledge graph interface

**Trigger phrases include:**
- "生成知识图谱" / "knowledge graph"
- "可视化知识" / "visualize knowledge"
- "创建图谱" / "create graph"
- "知识网络" / "knowledge network"
- "实体关系图" / "entity relationship"
- "概念图谱" / "concept map"

**Also trigger when:**
- User uploads text files (.txt, .md, .json) and asks to visualize relationships
- User mentions "科技感" / "tech style" / "futuristic" + visualization
- User wants to see connections between concepts/entities in their content

## What This Skill Does

1. **Analyzes Input Text**
   - Extracts entities (people, places, organizations, concepts)
   - Identifies relationships between entities
   - Categorizes entities into types
   - Generates structured knowledge data (nodes + edges)

2. **Generates Visualization**
   - Creates an interactive HTML visualization
   - Applies futuristic/tech visual styling
   - Implements requested interactivity features

3. **Provides Output**
   - Single HTML file for quick preview
   - Complete project structure if requested
   - Clean, production-ready code

## Visual Style: Future Tech

The generated visualization uses:
- **Color Scheme**: Deep navy (#0a0e27) to deep purple (#1a1a3e) background
- **Accent Colors**: Cyan (#00d4ff), Electric blue (#4facfe), Purple (#a855f7)
- **Node Styling**: Glowing effects, gradient fills, subtle pulse animations
- **Edge Styling**: Animated flowing lines, gradient strokes, subtle glow
- **Typography**: Modern sans-serif (Orbitron for titles, system fonts for content)
- **Effects**: Particle background, subtle grid patterns, glass-morphism cards

## Interactivity Features

Always include:
- **Pan & Zoom**: Drag canvas, mouse wheel zoom
- **Node Interaction**: Click to highlight, hover for details
- **Mini Map**: Overview of entire graph
- **Language Switcher**: Toggle between Chinese and English UI

Include based on complexity:
- **Expand/Collapse**: Click node to show/hide related nodes
- **Search**: Filter nodes by name
- **Node Details Panel**: Show entity information on click
- **Export**: Download as PNG/SVG

## Input Processing

### Text Input
Accept plain text, markdown, or structured content. Extract:
- Named entities (using patterns and common entity types)
- Implicit relationships (co-occurrence, proximity)
- Explicit relationships (action verbs, prepositions)

### File Input
Support:
- `.txt` - Plain text files
- `.md` - Markdown files
- `.json` - Structured data (entities array, relations array)

## Output Structure

### Single HTML File
```
knowledge-graph.html  # Self-contained, open in browser
```

### Complete Project (Optional)
```
knowledge-graph-project/
├── index.html
├── css/
│   └── styles.css
├── js/
│   ├── graph.js      # D3.js or similar visualization
│   ├── parser.js     # Text analysis logic
│   └── ui.js         # Interactions
└── assets/
```

## Bilingual Support

The generated visualization MUST support both Chinese and English:

### UI Language Switching
- Add a language toggle button in the header (top-right corner)
- Default to detecting input text language
- Smooth transition when switching languages
- **IMPORTANT**: Language toggle buttons must ALWAYS remain visible. Do NOT hide the language switcher buttons when switching languages. Use a separate class or attribute to distinguish the toggle buttons from other translatable elements.

### Translatable Elements
- All UI labels and buttons
- Node type legends
- Tooltips and help text
- Error messages and prompts

### Default Translations
| English | Chinese |
|---------|---------|
| Knowledge Graph | 知识图谱 |
| Search... | 搜索... |
| Nodes | 节点 |
| Relationships | 关系 |
| Person | 人物 |
| Organization | 组织 |
| Concept | 概念 |
| Product | 产品 |
| Location | 地点 |
| Details | 详情 |
| Connections | 连接 |
| Export PNG | 导出PNG |
| Reset View | 重置视图 |
| Mini Map | 小地图 |

## Code Requirements

- Use D3.js or vis.js for visualization (CDN links OK for single file)
- Pure vanilla JavaScript (no frameworks unless requested)
- Responsive design for different screen sizes
- Graceful handling of large graphs (100+ nodes)
- Accessible color contrast

## Example

**Input:**
```
马化腾是腾讯公司的创始人，腾讯成立于1998年。腾讯还开发了微信和QQ两款产品。
马云创立了阿里巴巴集团，主要业务包括淘宝和天猫。刘强东是京东的创始人。
```

**Output Nodes:** [马化腾, 腾讯, 微信, QQ, 马云, 阿里巴巴, 淘宝, 天猫, 刘强东, 京东]

**Output Edges:**
- 马化腾 -> 创立 -> 腾讯
- 腾讯 -> 开发 -> 微信
- 腾讯 -> 开发 -> QQ
- 马云 -> 创立 -> 阿里巴巴
- 阿里巴巴 -> 包含 -> 淘宝
- 阿里巴巴 -> 包含 -> 天猫
- 刘强东 -> 创立 -> 京东

The visualization would show these entities as glowing nodes connected by animated edges, with the futuristic tech styling applied.
