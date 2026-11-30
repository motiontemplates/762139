<a href="https://motiongit.com/@adunext/vibrant-poster"><img src="assets/hero.svg" alt="MotionGit · 活力海报 · 口播讲解" width="100%"></a>

# 活力海报 · 口播讲解

用高对比海报、大字、清单和图形关系配合口播，含原生动画与新增组件，横屏独立编排。

**16:9 · 1920 × 1080 · 60 fps · v2.7.18-alpha.12** · [@adunext](https://motiongit.com/@adunext) · [English](README.md)

Motion 模板现已接入背景音乐、贴纸、图片和视频等素材接口，并提供免费背景音乐及免费素材检索。升级版模板仍然 **100% 免费开源**。请从下方 MotionGit 官网下载升级版，官网按账号提供接口访问，防止批量请求滥用。素材接口的免费范围以官网说明为准。

**[官网下载 .motion](https://motiongit.com/@adunext/vibrant-poster)**
https://motiongit.com/@adunext/vibrant-poster

Demo 已公开，下载开放状态以官网为准。

## Demo

[![动画预览](assets/preview.gif)](https://motiontemplates.github.io/762139/zh.html)

[查看完整样片](https://motiongit.com/@adunext/vibrant-poster) · [播放视频](https://media.openaicut.com/previews/623/draft-en-e9dd279eebe9.mp4)

![模板构图与动效细节](assets/compositions.jpg)

## 技术原理

- 声明的运行配置：adu-authored-unit/1。
- 通过模板参数和预设，将本期文字、数据或素材映射到已有动画工程。
- 模板按本期内容的语义和数量选择已制作的原生动画单元，再按包内规则组合。
- 已声明时长随本期配音适配，最终节奏由包内制作计划确定，样片时长不是固定成片时长。

样片时长: **194s**. 已声明输出为 1920 × 1080，60 fps；公开样片 194 秒。 按实际包的参数边界制作；增加素材不会自动增加场景。

## 输入素材与内容

- **可选:** 原生口播流程使用的本期人物视频与原声。
- **必需:** 与本期口播匹配的文稿或 SRT 字幕。
- **可选:** 对话中已有的主题、关键要点与输出偏好，由助手整理为方案。

适用内容: User narration with bold typographic emphasis · Explicit media, checklists and illustrative relationships

## 运行环境

- 模板声明使用 Python 和 Node.js。具体工具与版本以下载包为准。
- 按下载包的依赖锁和 setup/check 说明检查已有工具，只补齐缺项，并验证预览。

## 使用模板

1. 从[模板页面](https://motiongit.com/@adunext/vibrant-poster)获取当前版本的完整 .motion。
2. 按包内说明解压或加载，读取 README 和引用的制作指南。
3. 使用本期内容与素材，复用已有环境，按包内入口制作并查看实际预览。

可将下面这段请求与仓库地址交给助手：

> https://github.com/motiontemplates/762139
>
> 请使用这个 .motion 模板制作。模板地址：https://motiongit.com/@adunext/vibrant-poster。取得模板后按其说明解压或加载，读取包内 README 和引用的指南，复用已有环境，用我的内容制作并展示实际预览。

## .motion 格式

MotionGit .motion 是可复用的视频模板格式，组织动画工程、参数、素材、依赖与制作指南。运行时按本期内容再次制作，输出 MP4 等成片。 [格式说明](https://motiongit.com/spec)

[版本、许可与完整下载](https://motiongit.com/@adunext/vibrant-poster) · [制作参考](ASSISTANT.zh-CN.md)
