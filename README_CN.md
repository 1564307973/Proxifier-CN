<div style="display: flex; align-items: center;">
  <h1 style="margin: 0;">
    <img src="https://www.proxifier.com/favicon.png" alt="Proxifier" style="width:32px; vertical-align:middle; margin-right: 5px;">
    Proxifier-CN
  </h1>
</div>

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![GitHub issues](https://img.shields.io/github/issues/1564307973/Proxifier-CN)
![GitHub forks](https://img.shields.io/github/forks/1564307973/Proxifier-CN)
![GitHub stars](https://img.shields.io/github/stars/1564307973/Proxifier-CN)
![GitHub watchers](https://img.shields.io/github/watchers/1564307973/Proxifier-CN)

## 语言选择

- 中文
- [English](README.md)

---

## 项目简介

Proxifier-CN 是一款针对 [Proxifier](https://www.proxifier.com/) 软件的汉化版本，旨在帮助国内用户更方便地使用 [Proxifier](https://www.proxifier.com/) 的强大功能，提升用户体验。

⚠ **温馨提示**：请勿询问或讨论与官方授权密钥（key）相关的问题。

---

## 目录

- [功能与特点](#功能与特点)
- [官方更新日志](#官方更新日志)
- [安装与使用](#安装与使用)
- [汉化截图](#汉化截图)
- [反馈渠道](#反馈渠道)
- [注意事项](#注意事项)
- [常见问题解答（FAQ）](#常见问题解答faq)
- [试用示例](#试用示例)
- [许可证](#许可证)

---

## 💡 功能与特点

✅ **完整汉化**：将原版界面、提示及文档全面转换为中文。  
✅ **保留原版功能**：确保所有核心功能正常运行，与官方版本保持一致。  

---

## 📝 官方更新日志

### 📅 版本 4.12 （2023.09.25）
- 🔧 更新了网络驱动程序以满足最新的 Microsoft 要求
- 🛠 修复了 ARM 平台上的驱动程序安装问题
- 📊 改进了错误报告
- 🎨 较小的网络和 UI 改进

### 📅 版本 4.15 Beta（2026.12.01）
- 🔧 修复 UDP 套接字处理程序泄漏问题
- 🔒 安全更新
- 🎨 少量界面改进

📢 *压缩包按 Proxifier 版本分类。4.15 汉化包为测试版，请务必使用与已安装版本对应的汉化包。*

---

## 📦 安装与使用

### Proxifier v4.12 汉化安装包

1. 下载 [Proxifier v4.12 Chs.7z](4.12/Proxifier%20v4.12%20Chs.7z)。
2. 解压后包含：
   - `ProxifierSetup.exe`：官方 v4.12 安装包。
   - `CN` 文件夹：汉化过的程序文件。
3. 安装官方 Proxifier 后，将 `CN` 文件夹内的文件覆盖到程序安装目录即可完成汉化。

### Proxifier v4.12 便携版

下载并解压 [Proxifier PE v4.12 Chs.7z](4.12/Proxifier%20PE%20v4.12%20Chs.7z)，然后直接运行便携版程序。此压缩包内的程序为 Proxifier PE v4.12。

### Proxifier v4.14 汉化包

- 标准版：[Proxifier v4.14 Chs.rar](4.14/Proxifier%20v4.14%20Chs.rar)
- 便携版：[Proxifier PE v4.14 Chs.rar](4.14/Proxifier%20PE%20v4.14%20Chs.rar)

请仅将这些压缩包用于对应的 v4.14 版本。

### Proxifier v4.15 汉化测试版

1. 从 [4.15-Beta 文件夹](4.15-Beta/) 下载并安装原版 `ProxifierSetup.exe`。
2. 标准版汉化文件有两种获取方式：下载 [Proxifier-v4.15-Chs-Beta.zip](4.15-Beta/Proxifier-v4.15-Chs-Beta.zip)，或直接从 [`CN` 文件夹](4.15-Beta/CN/)获取文件，然后替换程序安装目录中的对应文件。ZIP 只是将 `CN` 目录里的相同三个文件打包，二选一即可，无需重复下载。
3. 便携版测试包：[ProxifierPE-v4.15-Chs-Beta.zip](4.15-Beta/ProxifierPE-v4.15-Chs-Beta.zip)。

此版本仅供测试。汉化后的可执行文件修改了资源，因此不再保留原版数字签名；原始安装包和便携包仍保留在同一目录。

---

## 🖼️ 汉化截图

### Proxifier 汉化版
![Proxifier 汉化版](assets/Proxifier%202025-03-29%20191255.png)
*Proxifier 汉化版界面示例*

### Proxifier PE 汉化版
![Proxifier PE 汉化版](assets/Proxifier%20PE%202025-03-29%20191144.png)
*Proxifier PE 汉化版界面示例*

---

## 📮 反馈渠道

欢迎通过以下方式反馈使用中的问题或建议：
- **🐛 GitHub Issues**：在本仓库的 [Issues](https://github.com/1564307973/Proxifier-CN/issues) 中提交反馈。
- **📧 邮件**：发送邮件至 [1564307973@qq.com](mailto:1564307973@qq.com) 反馈您的意见。

---

## 📢 注意事项

- ⚠ 本汉化版仅对 [Proxifier](https://www.proxifier.com/) 软件进行汉化，用户仍需购买正版授权才能使用全部功能。Proxifier 软件提供一个月的免费试用期，试用期结束后需购买授权密钥。

---

## ❓ 常见问题解答（FAQ）

### 1. 无法打开 [Proxifier](https://www.proxifier.com/) 或出现错误提示
- 请确保已安装所有必要的运行库。Proxifier 使用 C++ 编写，建议安装 [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)。
  
### 2. 如何下载和安装汉化包？
请参考上面的 [安装与使用](#安装与使用) 部分，按照步骤下载和安装汉化包。

### 3. 汉化包适用于哪些版本的 [Proxifier](https://www.proxifier.com/)？
汉化包按版本区分。仓库提供 Proxifier 4.12、4.14 汉化包，以及供测试的 4.15 Beta 版。请勿将汉化包用于其他版本。

### 4. 安装汉化包后遇到问题怎么办？
请通过 GitHub Issues 或发送邮件至 [1564307973@qq.com](mailto:1564307973@qq.com) 反馈您的问题，我们会尽快回复。

### 5. 是否需要购买正版授权？
是的，Proxifier 软件需要购买授权密钥才能使用全部功能。Proxifier 软件提供一个月的免费试用期，试用期结束后需购买授权密钥。如需正版授权和专业支持，请访问 [Proxifier 官方购买页面](https://www.proxifier.com/buy/)。

---

## 🚀 试用示例

### 示例 1：设置 HTTP 代理
1. 打开 [Proxifier](https://www.proxifier.com/)。
2. 在菜单栏中选择 `配置文件` -> `代理服务器`。
3. 点击 `添加` 按钮添加新的代理服务器。
4. 输入代理服务器地址和端口，选择代理协议（如 HTTP）。
5. 确认设置并保存。

### 示例 2：创建规则以指定应用程序通过代理访问网络
1. 打开 [Proxifier](https://www.proxifier.com/)。
2. 在菜单栏中选择 `配置文件` -> `代理规则`。
3. 点击 `添加` 按钮添加新的规则。
4. 输入规则名称，选择应用程序路径。
5. 在 `操作` 中选择使用的代理服务器。
6. 确认设置并保存。

---

## 📜 许可证

本项目基于 MIT 许可证开源，详情请见 [LICENSE](LICENSE) 文件。