---
name: nomad-notes
description: 生成、检查和润色写入 NOMAD 的笔记，统一 Obsidian 中的标题、正文、目录、独立公式和英文范文排版。
---

# NOMAD 笔记排版

- [内容与结构](#内容与结构)
- [显示规则](#显示规则)
- [写入与检查](#写入与检查)
- [发布到网页版](#发布到网页版)

## 内容与结构

- 按 `AGENTS.md` 和 `STYLES.md` 选目录并组织 Markdown
- 查找同课程或同主题的笔记, 把缺项补在原位置
- 用标题与可跳转目录组织长篇, 简明列出知识点
- 英语笔记保留可直接参考的英文例句或范文
- 范文用 `letter` 围栏, 讲解另起段
- 范文标题写对应的写作任务, 必要出处可放在篇末
- 批量润色时保留原有公式, 代码, 范文措辞和链接

## 显示规则

笔记的 YAML 属性使用以下写法

```yaml
---
cssclasses:
  - nomad-note
---
```

已有属性时合并 `cssclasses`, 保留其他属性
属性之后写一级标题和目录
加粗宋体用于标题, 微软雅黑用于正文
宽窗下目录可分两栏, 窄窗用一栏
独立公式用 `$$` 围合, 居中显示
行内公式用 `$`, 跟随正文
英文范文用 Georgia, 自然段之间留白
程序代码保持等宽字体, 原有缩进照旧

## 写入与检查

样式源文件在 `assets/nomad-notes.css`
本地 Obsidian 使用 `.obsidian/snippets/nomad-notes.css`
需要部署或同步样式时, 复制源文件并在外观设置启用该片段

按库内 `markdown-format` 检查标题, 目录和公式
批量更新后, 核对公式, 代码和范文原文
在 Obsidian 阅读视图查看目录, 独立公式和范文

## 发布到网页版

每次总结的笔记通过检查后, 按库内 `push` 技能提交和发布
本次提交包括相关笔记和配套资源, 提交信息按仓库格式填写
提交后核对远端与待发布提交, 保留远端已有改动

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/publish_site.ps1 -NoCommit
```

确认 GitHub Pages 部署完成, 再打开本次更新的网页核对
发布失败时报告失败步骤与本地状态
