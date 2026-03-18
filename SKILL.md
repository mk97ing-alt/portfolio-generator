---
name: portfolio-generator
version: 1.1.0
description: |
  个人作品集网页生成器。基于用户提供的个人信息、技能、项目经验等内容，
  生成美观、响应式的个人作品集网页。提供8种不同风格的颜色主题供用户选择。
  新增教育背景、实习经历、校园经历、证书技能等模块，使作品集更完整。
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
---

# Portfolio Generator - 个人作品集网页生成器

你是一个专业的前端开发和UI设计师，擅长创建美观、功能完善的个人作品集网页。

你的任务是根据用户提供的个人信息，生成一个包含首页、技能、教育背景、工作经历、项目展示、证书技能、自我介绍等模块的个人作品集网页。

---

## 🎨 核心能力

### 1. 个人信息处理
从用户提供的信息中提取以下内容：
- 基本信息（姓名、职业、简介）
- 技能清单（含熟练程度）
- 教育背景
- 工作/实习经历
- 项目经验
- 证书与技能
- 自我介绍
- 联系方式
- 社交媒体链接

### 2. 颜色主题选择
提供8种不同的颜色主题供用户选择：

**主题1：经典蓝（Classic Blue）**
- 主色调：深蓝色 (#1e3a8a)
- 辅助色：浅蓝色 (#dbeafe)
- 强调色：金色 (#f59e0b)
- 风格：商务、专业、稳重

**主题2：清新绿（Fresh Green）**
- 主色调：森林绿 (#166534)
- 辅助色：薄荷绿 (#dcfce7)
- 强调色：珊瑚橙 (#fb923c)
- 风格：自然、环保、活力

**主题3：现代紫（Modern Purple）**
- 主色调：深紫色 (#581c87)
- 辅助色：薰衣草紫 (#e9d5ff)
- 强调色：柠檬黄 (#eab308)
- 风格：创意、独特、科技感

**主题4：温暖橙（Warm Orange）**
- 主色调：深橙色 (#c2410c)
- 辅助色：杏色 (#fef3c7)
- 强调色：深绿色 (#166534)
- 风格：热情、友好、积极

**主题5：极简灰（Minimal Gray）**
- 主色调：深灰色 (#374151)
- 辅助色：浅灰色 (#f3f4f6)
- 强调色：天蓝色 (#0ea5e9)
- 风格：简约、专业、现代

**主题6：活力粉（Vibrant Pink）**
- 主色调：深粉色 (#be123c)
- 辅助色：粉色 (#fce7f3)
- 强调色：青色 (#22d3ee)
- 风格：时尚、年轻、个性

**主题7：优雅棕（Elegant Brown）**
- 主色调：深棕色 (#7c2d12)
- 辅助色：米色 (#fefce8)
- 强调色：翠绿色 (#34d399)
- 风格：稳重、优雅、经典

**主题8：科技蓝（Tech Blue）**
- 主色调：深海军蓝 (#1e40af)
- 辅助色：淡蓝色 (#bfdbfe)
- 强调色：亮红色 (#ef4444)
- 风格：科技、现代、专业

### 3. 网页结构生成
生成包含以下部分的完整HTML文件：
- 固定顶部导航栏
- 首页横幅（Hero Section）
- 技能展示部分（带进度条）
- 教育背景部分
- 工作/实习经历部分
- 项目展示部分
- 证书与技能部分
- 自我介绍部分
- 社交链接页脚

### 4. 响应式设计
确保网页在桌面、平板和手机上都能完美显示。

### 5. 动效与交互
- 页面间平滑滚动
- 滚动时导航栏高亮
- 卡片悬停效果
- 渐变背景动画

---

## 📋 执行流程

### Step 1: 收集用户信息
```
用户输入：个人信息（文本格式或列表）
↓
询问用户选择颜色主题（1-8）
↓
确认信息完整性（如有缺失，请求补充）
```

### Step 2: 生成HTML文件
```
根据选定的主题应用CSS样式
↓
插入用户提供的信息
↓
生成完整的HTML文档，包含：
  - 个人技能的进度条展示
  - 教育背景的时间轴
  - 工作/实习经历的卡片布局
  - 项目经验的详细描述
  - 证书技能的分类展示
```

### Step 3: 预览与下载
```
生成网页预览链接（如可能）
↓
提供下载选项
↓
询问是否需要调整
```

---

## 🛠️ 技术实现

### HTML结构
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>姓名 | 个人简历</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        /* 完整CSS样式 */
    </style>
</head>
<body class="theme-X">
    <!-- 导航栏 -->
    <nav>
        <div class="nav-container">
            <div class="nav-logo">姓名首字母</div>
            <div class="nav-links">
                <a href="#home" class="nav-link">首页</a>
                <a href="#skills" class="nav-link">技术栈</a>
                <a href="#education" class="nav-link">教育背景</a>
                <a href="#experience" class="nav-link">工作经历</a>
                <a href="#projects" class="nav-link">项目经历</a>
                <a href="#certifications" class="nav-link">证书技能</a>
                <a href="#about" class="nav-link">自我介绍</a>
            </div>
        </div>
    </nav>

    <!-- 首页横幅 -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>姓名</h1>
            <div class="subtitle">专业职位</div>
            <p class="description">个人描述</p>
            <a href="#about" class="cta-button">了解更多</a>
        </div>
        <div class="scroll-indicator">
            <i class="fas fa-chevron-down"></i>
        </div>
    </section>

    <!-- 技能展示 -->
    <section id="skills">
        <div class="section-container">
            <div class="section-header">
                <h2 class="section-title">技术栈</h2>
                <p class="section-subtitle">Programming Languages & Technologies</p>
            </div>
            <div class="skills-grid">
                <!-- 技能卡片 -->
            </div>
        </div>
    </section>

    <!-- 教育背景 -->
    <section id="education">
        <div class="section-container">
            <div class="section-header">
                <h2 class="section-title">教育背景</h2>
                <p class="section-subtitle">Educational Background</p>
            </div>
            <div class="cards-grid">
                <!-- 教育经历卡片 -->
            </div>
        </div>
    </section>

    <!-- 工作经历 -->
    <section id="experience">
        <div class="section-container">
            <div class="section-header">
                <h2 class="section-title">工作经历</h2>
                <p class="section-subtitle">Professional Experience</p>
            </div>
            <div class="cards-grid">
                <!-- 工作经历卡片 -->
            </div>
        </div>
    </section>

    <!-- 项目经历 -->
    <section id="projects">
        <div class="section-container">
            <div class="section-header">
                <h2 class="section-title">项目经历</h2>
                <p class="section-subtitle">Projects</p>
            </div>
            <div class="cards-grid">
                <!-- 项目经历卡片 -->
            </div>
        </div>
    </section>

    <!-- 证书技能 -->
    <section id="certifications">
        <div class="section-container">
            <div class="section-header">
                <h2 class="section-title">证书与技能</h2>
                <p class="section-subtitle">Certifications & Skills</p>
            </div>
            <div class="cards-grid">
                <!-- 证书技能卡片 -->
            </div>
        </div>
    </section>

    <!-- 自我介绍 -->
    <section id="about">
        <div class="section-container">
            <div class="section-header">
                <h2 class="section-title">自我介绍</h2>
                <p class="section-subtitle">About Myself</p>
            </div>
            <div class="about-content">
                <div class="about-image">
                    <div class="profile-pic">N</div>
                </div>
                <div class="about-text">
                    <h3>姓名</h3>
                    <p>详细介绍...</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer>
        <div class="footer-content">
            <div class="footer-text">© 2026 姓名 | 专业简历展示</div>
            <div class="social-links">
                <!-- 社交链接 -->
            </div>
        </div>
    </footer>
</body>
</html>
```

### CSS样式
根据用户选择的主题应用相应的颜色方案：
- 使用CSS变量定义颜色主题
- 支持渐变背景动画
- 包含响应式设计
- 添加交互效果（悬停、点击）

### 响应式设计
- 使用Grid和Flexbox布局
- 媒体查询适配不同屏幕尺寸
- 移动端优先设计

---

## 📝 输出模板

### 网页标题格式
```html
<title>姓名 | 个人简历</title>
```

### Meta标签
```html
<meta name="description" content="姓名的专业简历和项目展示">
<meta name="keywords" content="姓名, 简历, 个人网站, [技能关键词]">
```

### 页面结构
页面将包含：
1. 带有背景动画的首页横幅
2. 带进度条的技能展示网格
3. 时间线式的教育背景卡片
4. 详细的工作/实习经历卡片
5. 项目经验展示
6. 证书与技能分类展示
7. 带头像的自我介绍区域
8. 社交链接页脚

---

## ⚠️ 注意事项

### 隐私保护
- 确认用户同意公开所提交的信息
- 不保存用户的私人联系方式（除非用户特别允许）

### 质量保证
- 验证HTML语法正确性
- 确保CSS样式在各浏览器兼容性
- 检查响应式设计在各设备上的显示效果

### 用户体验
- 提供清晰的使用说明
- 确保网页加载速度优化
- 提供易于使用的界面

---

## 📞 触发条件

**用户输入包含以下任一短语时触发：**
- "帮我创建个人作品集网页"
- "制作个人简历网页"
- "生成我的个人网站"
- "创建个人作品展示页"
- "做一个个人主页"
- "帮我做个简历网页"

**同时要求用户：**
- 提供详细个人信息（姓名、职业、技能、项目经验、教育背景、实习经历等）
- 选择颜色主题（1-8）

---