# Minecraft-like Skill

基于 Claude Code 的图像生成技能——将任意照片**重建为 Minecraft 游戏世界中的场景**。不是体素滤镜，不是像素化，不是低多边形渲染，而是用 Minecraft 的方块世界规则、16×16 像素纹理、玩家/生物模型和色彩体系，重新演绎原图的内容。

## 效果展示

### 横图示例（上下布局：原图 ↑ / Minecraft ↓）

| 原图 | Minecraft 重建 |
|------|---------------|
| ![示例1-原图](examples/example1.png) | 原图位于上方 |
| ![示例3-原图](examples/example3.png) | 原图位于上方 |

### 竖图示例（左右布局：原图 ← / Minecraft →）

| 原图 | Minecraft 重建 |
|------|---------------|
| ![示例6-原图](examples/example6.png) | 原图位于左侧 |
| ![示例7-原图](examples/example7.png) | 原图位于左侧 |

### 更多示例

以下为 Minecraft 重建效果的对比展示：

![示例1](examples/example1.png)
*人物肖像 → Minecraft Steve/Alex 玩家模型*

![示例2](examples/eample2.png)
*动物 → Minecraft 生物模型*

![示例3](examples/example3.png)
*建筑场景 → Minecraft 方块建筑*

![示例4](examples/example4.png)
*风景 → Minecraft 方块世界*

![示例5](examples/example5.png)
*混合场景重建*

![示例6](examples/example6.png)
*竖图布局（左右排列）*

![示例7](examples/example7.png)
*竖图布局（左右排列）*

![示例8](examples/example8.png)
*横图布局（上下排列）*

![示例9](examples/example9.png)
*横图布局（上下排列）*

## 核心特性

### 🚫 硬约束（不可妥协）

- **像素级尺寸一致**：原图与 Minecraft 重建图必须具有完全相同的像素尺寸，不得多一个像素，不得少一个像素
- **严格轴对齐**：所有方块边缘只能是 0°（水平）或 90°（垂直），绝无斜线、倒角、斜面
- **3D 立体体积**：每个方块至少展示顶面+侧面两个可见面，具有真实透视深度
- **Minecraft 玩家/生物模型**：人物用 Steve/Alex 模型重建，动物用方块分段组合模型
- **无留白无边框**：对比图紧贴排列，作品边界即图片边界

### ⚠️ 重要约束

- 保留原图主体身份、构图、空间关系、色彩氛围
- 环境完全用 Minecraft 方块规则重建（方块阶梯地形、方块云、方块植被）
- 原图文字用像素字体重新渲染（无抗锯齿）
- 禁止幻觉——不引入原图没有的物体

### 🎨 风格特征

- 16×16 像素纹理 + 细微表面噪点
- Minecraft 色板约束
- 光影模组效果：AO 环境光遮蔽、柔影、体积光、Bloom 泛光
- 材质硬边界，无渐变过渡

## 输出布局

根据原图宽高比自动选择：

| 原图类型 | 布局 |
|---------|------|
| 横图 / 方图（宽度 ≥ 高度） | **上下排列**：上方原图 + 下方 Minecraft 重建图 |
| 竖图（高度 > 宽度） | **左右排列**：左侧原图 + 右侧 Minecraft 重建图 |

## 文件结构

```
├── SKILL.md                  # 技能定义（控制层）
├── references/
│   ├── prompt.md             # 执行提示词（执行层）
│   └── rules.md              # 硬性规则（约束层）
├── assets/
│   └── template.html         # 预览模板
├── examples/                 # 效果示例
└── README.md
```

## 安装与使用

### 前置条件

- Claude Code CLI 或 Claude Code IDE 扩展
- 具备图像生成能力的 Claude 模型（图生图 / 文生图）

### 安装

1. 克隆本仓库到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/zyqAbner/Minecraft-like-skill.git
```

2. 将 `SKILL.md` 放置到 Claude Code 的 skills 目录下，或将整个项目作为 skill 目录引入。

### 使用

1. 在 Claude Code 对话中上传一张照片
2. 说："把这个变成 Minecraft 风格"
3. 技能会自动识别主体类型、判断布局方向、生成 Minecraft 重建图并拼接对比输出

你也可以指定需求：
- "只要 Minecraft 版本，不用对比图"
- "生成 3 个不同光照的变体"
- "强化方块边缘"

## 技能架构

采用三层架构设计，解决大模型"忘记规则"的问题：

| 层级 | 文件 | 作用 |
|------|------|------|
| 控制层 | `SKILL.md` | 入口定义、工作流程、输出格式 |
| 执行层 | `references/prompt.md` | 图像生成提示词（🚫硬约束 → 风格定义 → ❌负面提示 → ✅自检清单） |
| 约束层 | `references/rules.md` | 规则优先级体系（🚫硬约束 / ⚠️重要约束 / 📋一般规则 / ✅验证规则） |

### 防遗忘策略

- **首因效应**：🚫 硬约束置于 prompt 最前
- **近因效应**：✅ 自检清单置于 prompt 末尾
- **量化表达**：用像素级精确描述代替模糊要求
- **负面提示**：显式禁止图像模型的审美偏见（平滑阴影、圆角、写实纹理等）
- **优先级标记**：🚫/⚠️/📋/✅ 视觉锚定约束等级

## 模型限制

本技能**仅允许使用图像生成模型**。严禁编写 Python 脚本（PIL / Pillow / OpenCV / NumPy 等）来绘制或拼接图片。

## License

MIT
