# fiction-writer · 中文创意写作

中文创意写作 skill，整合短篇小说生成与文字人味儿保留两大能力。

- **生成模式**：给一个想法或主题，先定剧情策略，再写出完整的、有钩子的中文短篇。
- **打磨模式**：把自己写的文字交给它，只做减法，帮你去掉 AI 味、不抹掉你的存在感。

---

## 在不同 Agent 中调用

### AISet 客户端

下载地址：https://aiqianji.com/download/

在聊天界面点击「agent」。

输入：请帮我安装 https://github.com/icodebase-cn/fiction_writer

```
/fiction-writer 帮我写一个武侠短篇，不会武功的书生误入江湖死局
```

或在聊天框直接输入触发词：

```
帮我生成一个悬疑短篇
```

### OpenClaw

OpenClaw 支持本地 skill 目录自动加载，将 `fiction-writer` 目录放入你的 skills 路径即可：

```bash
# 克隆后复制到 OpenClaw skills 目录
cp -r skills/fiction-writer ~/.openclaw/skills/
```

然后在对话中直接调用：

```
/fiction-writer 用《食神》那种跌落再翻身的结构，换成修仙故事
```

或自然语言触发：

```
这段我写得太烂了，帮我润色一下
```

### Hermes Agent

Hermes 通过 `SKILL.md` 中的 frontmatter 和 references 目录自动识别 skill。将 `fiction-writer` 目录放入 Hermes 的 skills 搜索路径：

```bash
cp -r skills/fiction-writer ~/.hermes/skills/
```

在 Hermes 中直接发送需求即可：

```
用 fiction-writer 帮我写一段开篇，主题是「一个快死的人走进酒肆」
```

或触发打磨模式：

```
这段文字 AI 味太重，帮我改得像人写的：[粘贴文字]
```

---

## 快速开始

### 生成模式示例

**示例 1：直接写**

```
帮我写一个武侠短篇，不会武功的书生误入江湖死局
```

**示例 2：先给选项**

```
帮我生成一个小说，先给几个方向让我选
```

**示例 3：参考经典桥段（不照搬）**

```
用《食神》那种跌落神坛再公开翻身的结构，换成修仙故事
```

**示例 4：先搜再写**

```
先搜一下《太白金星有点烦》的公开资料，再改成现代组织内斗爽文
```

### 打磨模式示例

**示例 1：润色自己写的**

```
这段我写的，帮我润色一下，别改太狠：
[粘贴你的文字]
```

**示例 2：去 AI 味**

```
这段 AI 味太重了，帮我改得像人写的：
[粘贴文字]
```

**示例 3：指定修改方向**

```
这个开篇太平了，换成更抓人的画面
```

---

## 生成模式流程

```
你给想法/主题
  ↓
如果想法模糊 → 给你 3–4 个紧凑选项
  ↓
给你策略 + 大纲，等你确认
  ↓
你确认后写完整短篇
  ↓
去 AI 味 + 按题材质量评分自检
  ↓
返回正文
```

---

## 打磨模式原则

1. **只做减法，少动。** 每一处改动都要能说出「原文这里真正拌绊了」。
2. **毛边先假设是手迹，不是瑕疵。** 冗余、口语、不工整的句式，删之前问：删掉以后，说话的人还在吗？
3. **不写金句。** 改稿时写出的工整对仗/漂亮比喻是警报。
4. **逐处交代改动。** 返回时会列出每处改动、原因，以及拿不准的标注。
5. **上限是隐形。** 最好的结果是读者完全感觉不到 AI 来过。

---

## 支持题材

武侠、修仙/仙侠、悬疑推理、现代职场/都市、科幻、情感/爱情、短剧风、网文样章。

---

## 参考文件

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 主技能文件，包含完整规则 |
| `references/prewrite-interview.md` | 前期访谈模板 |
| `references/inspiration-remix-playbook.md` | 经典桥段重构卡牌库 |
| `references/story-engines.md` | 剧情引擎参数 |
| `references/craft-techniques.md` | 通用写作技法矩阵 |
| `references/genre-quality-rubric.md` | 分题材质量评分 |
| `references/anti-ai-language.md` | 去 AI 味语言规则 |
| `references/polish-checklist.md` | 改稿事后检查清单 |
| `references/case-study.md` | 改稿案例三版对比 |
---

## 版权

版权所有 © 深圳市千集技术有限公司。欢迎转载，请保留版权信息。

---

## 许可证

MIT
