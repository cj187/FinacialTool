# 信贷助手 - 视觉优化计划

## 项目概述
对现有 index.html 进行视觉品质升级，替换更精美的图片资源，增强CSS动效和交互体验。

## Stage 1 — 图片资源生成（并行）
生成以下高质量图片替换现有资源：
1. **ai-avatar-v2.png** - 更精美的卡通银行女助手头像
2. **ai-hero-chip.png** - 拜访欢迎页的3D AI科技视觉图
3. **ai-credit-hero.png** - 信贷助手欢迎页的3D AI视觉图
4. **icon-visit-v2.png** - 拜访入口3D图标
5. **icon-analysis-v2.png** - 分析入口3D图标
6. **icon-company-v2.png** - 公司图标（透明背景）

## Stage 2 — 代码视觉升级
基于新图片，对 index.html 进行以下优化：

### CSS层面
- 添加微交互动画（hover/active/transition）
- 优化卡片阴影和层次感
- 优化渐变色的品质
- 添加页面切换过渡动画
- 优化按钮和输入框的视觉反馈
- 添加骨架屏/加载状态样式
- 优化滚动体验（滚动吸附、平滑滚动）
- 添加 pulse/glow 等装饰性动画

### HTML/JS层面
- 替换图片引用路径
- 优化聊天消息的动画效果
- 优化表单交互体验
- 添加 toast 提示替代 alert
- 优化下拉菜单的动画
- 添加页面加载状态

## 技术方案
- 保持单文件HTML架构
- 图片使用 base64 inline 或 ./images/ 路径
- 所有CSS通过style标签内联
- JS保持原生，不引入额外框架
