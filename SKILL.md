---
name: notebooklm-batch-ppt
description: Use when batch converting PDFs from Google Drive folder to NotebookLM slide decks for elementary school teaching materials
---

# NotebookLM 批量生成美术课件 PPT

## Overview

使用 NotebookLM 批量将 Google Drive 文件夹中的 PDF 转换为小学美术课堂教学幻灯片。自动化流程：上传 PDF → 生成 Slide Deck → 并行处理多个文件。

## When to Use

**触发场景：**
- 用户指定 Google Drive 文件夹包含多个 PDF 教材
- 需要为每个 PDF 生成教学幻灯片
- 批量处理美术书、教科书等教学材料
- 目标输出：面向小学生的中文教学 PPT

**首选方法：SDK 自动化**
- 优先使用 `notebooklm-kit` SDK 实现完全自动化
- 无需浏览器界面，减少人工干预
- 适合批量处理多个 PDF

**不适用：**
- 单个 PDF 手动处理
- 非教学类文档
- 不需要 Slide Deck 的场景
- SDK 连接失败时的备用方案：浏览器自动化

## Core Workflow

### 方法对比

| 方法 | 优点 | 缺点 |
|------|------|------|
| **SDK 自动化** ✅ | 完全自动化，无需浏览器 | 需要配置 notebooklm-kit |
| **浏览器自动化** | 可视化，易于调试 | 需要手动操作界面 |

### SDK 自动化流程

```dot
digraph sdk_workflow {
    rankdir=TB;
    "扫描 PDF 目录" -> "连接 SDK";
    "连接 SDK" -> "创建 Notebook";
    "创建 Notebook" -> "添加 PDF Source";
    "添加 PDF Source" -> "调用 artifacts.create";
    "调用 artifacts.create" -> "轮询状态";
    "轮询状态" -> "下载 Slide PDF";
}
```

### 浏览器自动化流程

```dot
digraph browser_workflow {
    rankdir=TB;
    "打开 NotebookLM" -> "定位 Google Drive 文件夹";
    "定位 Google Drive 文件夹" -> "列出所有 PDF";
    "列出所有 PDF" -> "为每个 PDF 创建标签页";
    "为每个 PDF 创建标签页" -> "上传 PDF 到 Source";
    "上传 PDF 到 Source" -> "点击 Slide Deck";
    "点击 Slide Deck" -> "配置生成参数";
    "配置生成参数" -> "点击 Generate";
    "点击 Generate" -> "切换到下一个标签页";
    "切换到下一个标签页" -> "上传 PDF 到 Source" [label="还有未处理的 PDF"];
    "点击 Generate" -> "完成" [label="所有 PDF 处理完毕"];
}
```

## Step-by-Step Instructions

### 1. 打开 NotebookLM 并定位文件夹

```
1. 打开浏览器，访问 https://notebooklm.google.com
2. 点击 "Add source" 或 "Upload a source"
3. 选择 "Drive" 标签
4. 导航到用户指定的文件夹（如 "美术书"）
5. 确认文件夹内所有 PDF 文件可见
```

### 2. 为每个 PDF 创建标签页并上传

**并行处理策略：**
- 为每个 PDF 打开一个新的 NotebookLM 标签页
- 不要等待前一个生成完成
- 最大化并行处理效率

**上传步骤（每个标签页）：**
1. 点击 "Add source" → "Drive"
2. 选择对应的 PDF 文件
3. 等待 PDF 解析完成（状态显示为已添加）

### 3. 配置 Slide Deck 参数

**必须配置：**
| 参数 | 值 |
|------|-----|
| Language | 简体中文 |
| Format | Detailed Deck |
| Length | Default |

**提示词模板：**
```
设计一个面向小学生的美术课堂教学课件。
具体要求：
1. 页数：至少 15 页，循序渐进、由浅入深
2. 目标学生：三年级小学生（约 8-9 岁），语言通俗易懂，内容生动有趣
3. 教学目标：清晰定义每节课的美术知识点和技能目标
4. 内容结构：
   - 导入（激发兴趣）
   - 知识点讲解（结合教材素材）
   - 示范演示（步骤图解）
   - 学生创作环节
   - 作品展示与点评
   - 课堂小结与课后拓展
5. 视觉风格：
   - 色彩鲜明、活泼可爱，符合小学生审美
   - 与教材原有风格统一
   - 适当使用卡通插画、emoji 增添趣味性
6. 辅助素材：
   - 可联网搜索符合主题的优质美术教学资源
   - 提供课后练习或亲子创作建议
7. 交互设计：适当设置提问、思考题或互动环节
请确保课件内容丰富、专业且易于理解，适合直接用于课堂教学。
```

### 4. 批量生成流程

```
For each PDF in folder:
  1. 打开新标签页 → NotebookLM
  2. 上传 PDF 到 Source
  3. 点击 Studio → Slide Deck
  4. 点击 "Customize Slide Deck"
  5. 配置 Language/Format/Length
  6. 粘贴提示词
  7. 点击 "Generate"
  8. 立即切换到下一个标签页（不等待生成完成）
  9. Repeat
```

## Browser Automation Tips

**标签页管理：**
- 使用 `browser.open()` 为每个 PDF 创建新标签页
- 记录每个标签页的 `targetId`
- 使用 `browser.act()` 切换到指定标签页

**等待策略：**
- PDF 上传后等待 2-3 秒确保解析完成
- Slide Deck 生成无需等待，立即处理下一个
- 最后统一检查所有生成状态

**错误处理：**
- 如果 PDF 解析失败，重试上传
- 如果 Slide Deck 按钮不可用，检查 Source 是否已加载
- 如果标签页崩溃，重新打开并继续

## 🎯 方法一：SDK 自动化（推荐）

使用 `notebooklm-kit` SDK 实现完全自动化，无需浏览器界面操作。

### 核心脚本

**脚本位置：** `~/artbook-ppt/notebooklm_slide.mjs`

### 使用方法

```bash
# 进入脚本目录
cd ~/artbook-ppt

# 运行单个 PDF
node notebooklm_slide.mjs "/path/to/三下-3-3.pdf"
```

### SDK 核心代码

```javascript
import { NotebookLMClient } from 'notebooklm-kit';

// 1. 连接（使用浏览器传输）
const sdk = new NotebookLMClient({ transport: 'browser' });
await sdk.connect();

// 2. 创建/获取 Notebook
const notebook = await sdk.notebooks.create({ name: '三下-3-3' });
const notebookId = notebook.id;

// 3. 添加 PDF Source
const source = await sdk.sources.add.file(pdfPath, { notebookId });
const sourceId = source.id;

// 4. 生成 Slide Deck
const result = await sdk.artifacts.create({
    notebookId,
    sourceIds: [sourceId],
    type: 'SLIDE_DECK'  // ← 关键：指定类型
});

// 5. 轮询等待完成
while (result.state !== 'COMPLETE') {
    await sleep(5000);
    result = await sdk.artifacts.get(result.id, notebookId);
}

// 6. 下载
await sdk.artifacts.download(result.id, notebookId, outputPath);
```

### 批量处理脚本

创建 `batch_slides.js`：

```javascript
import { NotebookLMClient } from 'notebooklm-kit';
import fs from 'fs';
import path from 'path';

const PDF_DIR = '/Users/rodinz/Desktop/美术书';
const SLIDE_PROMPT = `设计一个面向小学生的美术课堂教学课件...
具体要求：
1. 页数：至少 15 页
2. 目标学生：三年级小学生
3. 教学目标：美术知识点和技能目标
4. 内容结构：导入、知识点讲解、示范演示、学生创作、作品展示、课堂小结
5. 视觉风格：色彩鲜明、活泼可爱
请确保课件内容丰富，适合课堂教学。`;

async function processAll() {
    const sdk = new NotebookLMClient({ transport: 'browser' });
    await sdk.connect();
    
    // 扫描 PDF 文件
    const pdfs = scanDir(PDF_DIR); // 实现目录扫描
    
    for (const pdfPath of pdfs) {
        console.log(`处理: ${path.basename(pdfPath)}`);
        
        const pdfName = path.basename(pdfPath, '.pdf');
        
        // 创建/获取 Notebook
        let notebooks = await sdk.notebooks.list();
        let notebook = notebooks.find(n => n.name === pdfName);
        let notebookId = notebook?.id;
        
        if (!notebookId) {
            const result = await sdk.notebooks.create({ name: pdfName });
            notebookId = result.id;
        }
        
        // 添加 Source
        try {
            const source = await sdk.sources.add.file(pdfPath, { notebookId });
            console.log(`  ✓ Source: ${source.id}`);
        } catch (e) {
            console.log(`  ⚠ Source 可能已存在`);
        }
        
        // 生成 Slide（不等待，立即处理下一个）
        const sources = await sdk.sources.list({ notebookId });
        const sourceIds = sources.map(s => s.id);
        
        const result = await sdk.artifacts.create({
            notebookId,
            sourceIds,
            type: 'SLIDE_DECK'
        });
        
        console.log(`  ✓ 已提交生成: ${result.id}`);
    }
    
    console.log('\n全部已提交，等待生成完成后检查...');
}

processAll();
```

### 运行批量处理

```bash
cd ~/artbook-ppt
node batch_slides.js
```

---

## 🌐 方法二：浏览器自动化

适用于需要手动配置或 SDK 不可用的情况。

### 步骤

1. 打开 NotebookLM 网站
2. 上传 PDF 到 Source
3. 点击 Slide Deck → Customize
4. 配置参数并点击 Generate
5. 等待生成完成

---

## Quick Reference

**关键 UI 元素定位：**
- Add source 按钮：通常在 Sources 面板顶部
- Drive 选项：文件选择器中的 "Drive" 标签
- Slide Deck 按钮：Studio 面板中的 "Slide Deck"
- Customize 按钮：Slide Deck 旁边的编辑图标
- Generate 按钮：配置面板底部

**文件命名约定：**
```
输入：{年级}-{单元}-{课}.pdf
例如：三下-3-3.pdf

输出：{年级}-{单元}-{课}-slide.pdf
例如：三下-3-3-slide.pdf
```

## Common Mistakes

| 错误 | 修正 |
|------|------|
| 等待每个 Slide 生成完成才处理下一个 | 立即切换到下一个标签页，并行处理 |
| 使用英文提示词 | 必须用中文提示词，确保输出为中文 |
| 忘记配置 Language 为简体中文 | 检查 Language 下拉框选择 |
| 在一个标签页处理所有 PDF | 每个 PDF 用独立标签页 |
| PDF 未解析完成就点击 Slide Deck | 等待 2-3 秒确保 Source 就绪 |

## Example Session

```
用户：处理 /Users/rodinz/Desktop/美术书/三年级下 的所有 PDF

执行：
1. 扫描目录，发现 10 个 PDF
2. 打开 10 个 NotebookLM 标签页
3. 每个标签页上传一个 PDF
4. 依次配置 Slide Deck 参数并点击 Generate
5. 全部提交后，等待生成完成
6. 下载所有生成的 PPT PDF
```

## Related Skills

- **artbook-ppt**: 美术书 PPT 生成的完整指南和脚本
- **notebooklm**: NotebookLM 基础操作

## Notes

### SDK 方法注意事项
- 需要安装 notebooklm-kit：`npm install notebooklm-kit`
- 使用 browser 传输时需要已登录的浏览器会话
- 首次运行会自动创建虚拟环境
- 每个 Slide Deck 生成约需 2-5 分钟

### 浏览器方法注意事项
- NotebookLM 需要有效的 Google 账号登录
- 每个 Slide Deck 生成约需 2-5 分钟
- 建议批量处理不超过 10 个文件，避免浏览器资源耗尽
- 生成完成后可在 NotebookLM 界面下载 PDF 格式幻灯片

### 脚本位置
- SDK 脚本：`~/artbook-ppt/notebooklm_slide.mjs`
- 批量处理脚本：`~/artbook-ppt/batch_slides.js`（需创建）
