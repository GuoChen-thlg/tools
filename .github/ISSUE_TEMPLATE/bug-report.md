---
name: Bug 报告 / Bug report
about: 工具算错了、页面出问题了、按钮点不动 / A tool gives wrong results or the page breaks
title: '[Bug] '
labels: bug
assignees: ''
---

<!--
请用中文或英文填写都可以，不必两边都写。
Fill this in Chinese or English — no need to write both.
-->

## 是哪个工具

<!-- 例如：JSON 格式化 /dev/json-beautify/ -->

Which tool:

## 实际发生了什么

What happened:

## 你期望的结果

What you expected:

## 复现步骤

<!-- 越具体越好：先做什么、再做什么。能稳定复现的问题才修得掉。 -->

Steps to reproduce: 1. 2. 3.

## 运行环境

- 浏览器与版本（如 Chrome 131 / Safari 18）：
- 操作系统（如 macOS 15 / Windows 11 / iOS 18）：
- 是否装了广告拦截扩展：

## 补充信息

<!--
- 截图能帮助定位，但请注意打码，别把真实的密钥、身份信息贴上来
- 如果是某个特定输入触发的，可以把它简化后贴出来，不用贴全部
-->

---

### 常见情况的排查建议

提交前可以对照一下，能省一轮往返：

- **JSON 相关工具报错**：JSON 不允许注释、尾随逗号、单引号，键名必须双引号
- **图片压缩后反而变大**：原图已经压到接近极限，此时应当保留原图
- **中文乱码**：确认输入编码是 UTF-8
- **完全没反应**：先试试无痕窗口，排除扩展干扰
