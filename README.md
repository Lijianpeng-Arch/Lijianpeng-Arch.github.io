# 李建鹏 · 个人简历与 AIGC 作品集网站

> 单文件、零依赖、零构建的个人作品集主页。暖纸杂志风设计，桌面 / 移动端自适应。

![网站预览](assets/preview.png)

## 在线预览

- **国内快速访问**：https://www.coze.cn/s/-tDSU9b1CHY/
- **GitHub Pages**：https://lijianpeng-arch.github.io/

## 收录作品

| # | 项目 | 简介 | 在线演示 | 源码 |
|---|------|------|---------|------|
| A | AI 简历优化助手 | 上传简历 + 目标岗位 JD，AI 输出诊断报告与改写建议 | [体验](demos/demo-a-resume.html) | [resume-agent](https://github.com/Lijianpeng-Arch/resume-agent) |
| B | 小红书爆款文案生成器 | 基于爆款笔记数据规律，一键生成标题 / 正文 / 标签 | [体验](demos/demo-b-xhs.html) | [xhs-copywriter-agent](https://github.com/Lijianpeng-Arch/xhs-copywriter-agent) |
| C | 行业研究多 Agent 系统 | 数据/市场/竞品/用户/报告 5 Agent 串行+并行协作，产出行业研究报告 | [体验](demos/demo-c-research.html) | [industry-research-agent](https://github.com/Lijianpeng-Arch/industry-research-agent) |

三个项目均为 **Python 标准库后端 + 原生前端 + MiniMax LLM API**，零框架依赖，一键启动。

- 作品集 PDF：[assets/_AIGC作品集-李建鹏-v6.pdf](assets/_AIGC作品集-李建鹏-v6.pdf)
- 简历 PDF：[assets/李建鹏-2026届.pdf](assets/李建鹏-2026届.pdf)

## 技术特点

- **单文件架构**：CSS / JS / 证件照（base64）全部内嵌于 `index.html`，无任何外部资源依赖
- **响应式布局**：桌面 1440px 与移动端 390px 均完整适配
- **设计语言**：Fraunces 衬线标题 + 暖纸底色 #FBF7F1 + 琥珀主色 #B45309，三项目各配主题色
- **GitHub 链接自动点亮**：`index.html` 顶部 `GITHUB_REPOS` 配置区填入仓库地址后，作品卡片的 GitHub 按钮自动从「待上传」变为可点击

## 部署到 GitHub Pages

1. 新建仓库，命名为 `lijianpeng-arch.github.io`（必须 Public）
2. 将本仓库全部文件上传（网页端 `Add file → Upload files`，直接拖入整个文件夹即可）
3. 等待 1~2 分钟，访问 `https://lijianpeng-arch.github.io/`

更新内容：重新上传同名文件覆盖即可，约两分钟生效。

## 本地预览

双击 `index.html` 即可。或：

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 联系方式

- **Tel**：151-4742-2842
- **Mail**：1928937943@qq.com
- **WeChat**：ljp9Tianguimo

---

*本页面由李建鹏与 AI 协作设计开发。*
