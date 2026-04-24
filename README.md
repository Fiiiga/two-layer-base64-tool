# 二段Base64加密解密工具

这是一个基于 HTML + JavaScript 的**本地网页工具**，可以对URL、CDK 或任意文本进行 **二段 Base64 加密** 和 **解密**。适合制作解密小游戏、兑换码隐藏、或者 CTF 类型题目。

---

## 功能

### 1. 加密

- 输入原始文本（URL、CDK 或其他内容）
- 自动：
  1. Base64 编码
  2. 分段（可自定义段长）
  3. 添加编号
  4. 打乱顺序
  5. 再 Base64 编码输出
- 输出加密后的密文，可用于游戏关卡或分享

### 2. 解密

- 输入加密后的密文
- 自动：
  1. Base64 解码
  2. 拆分行
  3. 按编号排序
  4. 拼接内容
  5. Base64 解码还原原文
- 输出原始 URL/CDK/文本

---

## 使用方法

1. 下载或克隆本项目：

   ```bash
   git clone https://github.com/Fiiiga/two-layer-base64-tool.git
   打开 index.html 文件（双击或浏览器打开）
   在 输入框 输入你的文本或密文
   点击 加密 或 解密 按钮
   查看输出结果
   ```


⸻

示例
原始文本：
https://github.com/Fiiiga
加密输出（示意）：
MS5hSFIwY0hNNkx5OW4KMi5hWFJvZFdJdVkyOXQKMy5MMFpwYVdsbllRPT0=
解密回原文：
https://github.com/Fiiiga


⸻

文件结构
two-layer-base64-tool/
│
├─ index.html        # 主工具网页
└─ README.md         # 项目说明文档


⸻

注意事项
工具完全在浏览器端运行，无需服务器
支持现代浏览器（Chrome、Firefox、Edge、Safari）
加密长度和分段长度可在源码中修改


⸻

许可证
本项目采用 MIT 许可证，允许自由使用、修改和分发：
MIT License


⸻

开发者
作者：Fiiiga

GitHub: https://github.com/Fiiiga
---
