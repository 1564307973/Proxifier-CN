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

## Language Options

- [中文](README_CN.md)
- English

---

## Introduction

Proxifier-CN is a Chinese localization of the [Proxifier](https://www.proxifier.com/) software, aimed at helping domestic users more conveniently use the powerful features of [Proxifier](https://www.proxifier.com/) and enhance the user experience.

⚠ **Note**: Please do not inquire about or discuss official license keys (keys) related issues.

---

## Table of Contents

- [Features](#features)
- [Official Changelog](#official-changelog)
- [Installation and Usage](#installation-and-usage)
- [Screenshots](#screenshots)
- [Feedback](#feedback)
- [Notices](#notices)
- [FAQ](#faq)
- [Examples](#examples)
- [License](#license)

---

## 💡 Features

✅ **Complete Localization**: Fully convert the original interface, prompts, and documentation to Chinese.  
✅ **Retain Original Functions**: Ensure all core functions operate normally and remain consistent with the official version.  

---

## 📝 Official Changelog

### 📅 Version 4.12 (2023.09.25)
- 🔧 Updated network drivers to meet the latest Microsoft requirements.
- 🛠 Fixed driver installation issues on the ARM platform.
- 📊 Improved error reporting.
- 🎨 Minor network and UI improvements.

### 📅 Version 4.15 Beta (2026.12.01)
- 🔧 Fixed UDP socket handler leaks.
- 🔒 Security updates.
- 🎨 Minor UI improvements.

📢 *Packages are grouped by Proxifier version. The 4.15 package is a beta build for testing; always use a localization package that matches the installed version.*

---

## 📦 Installation and Usage

### Proxifier v4.12 Chinese Package

1. Download [Proxifier v4.12 Chs.7z](4.12/Proxifier%20v4.12%20Chs.7z).
2. Extract it to find:
   - `ProxifierSetup.exe`: Official v4.12 installer.
   - `CN` folder: Localized program files.
3. Install the official Proxifier, then replace the files in the installation directory with those in the `CN` folder to complete the localization.

### Proxifier v4.12 Portable Edition

Download and extract [Proxifier PE v4.12 Chs.7z](4.12/Proxifier%20PE%20v4.12%20Chs.7z), then run the portable program. This archive contains Proxifier PE v4.12.

### Proxifier v4.14 Chinese Packages

- Standard Edition: [Proxifier v4.14 Chs.rar](4.14/Proxifier%20v4.14%20Chs.rar)
- Portable Edition: [Proxifier PE v4.14 Chs.rar](4.14/Proxifier%20PE%20v4.14%20Chs.rar)

Use these archives only with the matching v4.14 edition.

### Proxifier v4.15 Chinese Beta

1. Download and install the original `ProxifierSetup.exe` from the [4.15-Beta folder](4.15-Beta/).
2. For the standard edition, either download [Proxifier-v4.15-Chs-Beta.zip](4.15-Beta/Proxifier-v4.15-Chs-Beta.zip) or get the files from the [`CN` folder](4.15-Beta/CN/), then replace the installed program files. The ZIP is a convenient package of the same three files in `CN`; you only need one of these options.
3. For the portable edition, use [ProxifierPE-v4.15-Chs-Beta.zip](4.15-Beta/ProxifierPE-v4.15-Chs-Beta.zip).

This is a test build. The localized executables have modified resources and no longer retain the original digital signature. The original installer and portable package are kept alongside the localized files.

---

## 🖼️ Screenshots

### Proxifier Chinese Version
![Proxifier Chinese Version](assets/Proxifier%202025-03-29%20191255.png)
*Example of Proxifier Chinese Version interface*

### Proxifier PE Chinese Version
![Proxifier PE Chinese Version](assets/Proxifier%20PE%202025-03-29%20191144.png)
*Example of Proxifier PE Chinese Version interface*

---

## 📮 Feedback

Feel free to provide feedback on usage issues or suggestions through the following channels:
- **🐛 GitHub Issues**: Submit feedback in the [Issues](https://github.com/1564307973/Proxifier-CN/issues) section of this repository.
- **📧 Email**: Send your feedback to [1564307973@qq.com](mailto:1564307973@qq.com).

---

## 📢 Notices

- ⚠ This localization only applies to the [Proxifier](https://www.proxifier.com/) software. Users still need to purchase a genuine license to use all features. Proxifier software offers a one-month free trial period, after which a license key is required.

---

## ❓ FAQ

### 1. Cannot open [Proxifier](https://www.proxifier.com/) or see error messages
- Ensure all necessary runtime libraries are installed. Proxifier is written in C++, and it is recommended to install the [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

### 2. How to download and install the Chinese package?
Refer to the [Installation and Usage](#installation-and-usage) section above and follow the steps to download and install the Chinese package.

### 3. Which versions are supported by the Chinese package?
Packages are version-specific. The repository includes packages for Proxifier 4.12 and 4.14, plus a 4.15 beta build for testing. Do not apply a package to a different version.

### 4. Problems after installing the Chinese package?
Please provide feedback through GitHub Issues or send an email to [1564307973@qq.com](mailto:1564307973@qq.com), and we will respond as soon as possible.

### 5. Do I need to buy a genuine license?
Yes, Proxifier software requires a license key to use all features. Proxifier software offers a one-month free trial period, after which a license key is required. For genuine licenses and professional support, visit the [Proxifier official purchase page](https://www.proxifier.com/buy/).

---

## 🚀 Examples

### Example 1: Setting up an HTTP proxy
1. Open [Proxifier](https://www.proxifier.com/).
2. In the menu bar, select `Profile` -> `Proxy Servers`.
3. Click the `Add` button to add a new proxy server.
4. Enter the proxy server address and port, and select the proxy protocol (e.g., HTTP).
5. Confirm the settings and save.

### Example 2: Creating rules for applications to access the network through proxies
1. Open [Proxifier](https://www.proxifier.com/).
2. In the menu bar, select `Profile` -> `Proxy Rules`.
3. Click the `Add` button to add a new rule.
4. Enter the rule name and select the application path.
5. In the `Action` section, select the proxy server to use.
6. Confirm the settings and save.

---

## 📜 License

This project is open-source under the MIT License. See the [LICENSE](LICENSE) file for details.