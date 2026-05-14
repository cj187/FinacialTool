## 项目概述
信贷助手 - 移动端风格的静态 Web 应用，提供 AI 信贷咨询、拜访记录、报告分析、财报识别等功能。

## 技术栈
- 原生 HTML + CSS + JavaScript
- CDN 引入 marked.js（Markdown 渲染）
- 无框架依赖，纯静态页面
- Python HTTP 服务器提供预览/部署服务
- LocalStorage 数据持久化

## 目录结构
```
/workspace/projects/
├── index.html          # 主入口，单文件应用（约4300行）
├── images/             # 图片资源
├── scripts/            # 预览和部署脚本
│   ├── coze-preview-build.sh
│   ├── coze-preview-run.sh
│   ├── coze-deploy-build.sh
│   └── coze-deploy-run.sh
├── .coze               # Coze 项目配置
├── AGENTS.md           # 本文件
├── current_home.png    # 首页截图
├── v2_home.png         # V2 版本截图
├── plan.md             # 视觉优化计划
└── plan-v2.md          # 第二轮优化计划
```

## 关键入口 / 核心模块
- **index.html**：单文件应用，包含所有页面和逻辑
  - 首页（问鼎AI）
  - 信贷助手页面
  - 拜访一页通欢迎页
  - 拜访列表页
  - 拜访报告显示页
  - **财报识别工作台**（新增）
  - **财报处理记录列表**（新增）
  - 底部导航栏

## 财报识别模块（Financial Statement Workspace）

### 功能概述
面向银行信贷场景，通过AI大模型自动提取、映射和标准化财务报表数据。支持三大报表类型：
- 资产负债表（balance_sheet）：27个标准字段
- 利润表（income_statement）：13个标准字段
- 现金流量表（cash_flow）：15个标准字段

### 工作流程（4步）
1. **上传报表**：拖拽/选择图片，智能页码提取，文件排序管理
2. **财报识别**：模板选择，AI提取，置信度评估，行内编辑
3. **财报映射**：AI智能映射，手动映射，映射状态可视化
4. **导出结果**：JSON预览（语法高亮），复制/下载JSON/Excel

### 关键函数
- `initFsWorkspace()`：初始化工作台
- `renderStepIndicator()`：渲染步骤指示器
- `renderFileList()`：渲染文件列表
- `handleFsUpload()`：处理上传和AI识别
- `simulateFsExtract()`：仿真AI提取数据
- `renderExtractResult()`：渲染提取结果表格
- `renderMapStep()`：渲染映射步骤
- `handleFsAiMap()`：AI智能映射
- `simulateFsMapping()`：仿真AI映射
- `renderExportStep()`：渲染导出步骤
- `buildExportData()`：构建导出数据结构
- `renderFsHistory()`：渲染历史记录

### 数据存储
- `STORAGE_KEYS.FS_HISTORY`：处理记录列表
- LocalStorage 存储，支持增删改查

### AI提示词
- `PROMPT_TEMPLATES`：提取提示词模板（支持 `/no_think` 标记）
- `MAPPING_PROMPT`：映射提示词模板
- 标准字段定义：`STANDARD_FIELDS`
- 报表类型名称：`REPORT_TYPE_NAMES`

## 运行与预览
- 静态文件，可直接用浏览器打开 `index.html`
- 预览服务：`bash scripts/coze-preview-run.sh`（端口 5000）
- 部署服务：`bash scripts/coze-deploy-run.sh`（端口 5000）

## Coze 配置说明
- **sub_id**: `777895a6`
- **project_type**: `web`
- **preview_enable**: `enabled`
- **deploy.profile.kind**: `service`
- **deploy.profile.flavor**: `web`
- **requires**: `[]`（纯静态文件，无需运行时）

## 用户偏好与长期约束
- 保持单文件 HTML 架构
- 图片使用 base64 inline 或 ./images/ 路径
- 所有 CSS 通过 style 标签内联
- JS 保持原生，不引入额外框架
- UI风格遵循项目现有设计规范（渐变按钮、卡片阴影、动画等）

## 常见问题和预防
- 无需构建步骤，直接部署静态文件
- 确保图片路径正确（./images/ 或 base64）
- 预览和部署都使用 Python 内置 http.server（端口 5000）
- 财报识别当前使用仿真数据，实际对接需要替换 `simulateFsExtract()` 和 `simulateFsMapping()` 函数
