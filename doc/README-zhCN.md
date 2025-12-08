# Zotero 笔记导出

[![zotero target version](https://img.shields.io/badge/Zotero-7%20%7C%208-green?style=flat-square&logo=zotero&logoColor=CC2936)](https://www.zotero.org)
[![Using Zotero Plugin Template](https://img.shields.io/badge/Using-Zotero%20Plugin%20Template-blue?style=flat-square&logo=github)](https://github.com/windingwind/zotero-plugin-template)

将 Zotero 笔记中的词汇导出到 [Anki](https://apps.ankiweb.net/) 和 [欧路词典](https://www.eudic.net/) 记忆卡片应用程序。

[English](../README.md) | [简体中文](README-zhCN.md)

## 功能特性

- 📝 **提取词汇**: 自动从 Zotero 笔记中提取高亮显示的词汇
- 🎴 **Anki 集成**: 通过 AnkiConnect API 将词汇导出到 Anki 卡组
- 📚 **欧路词典集成**: 将词汇导出到欧路词典生词本
- 🎨 **自定义过滤器**: 按笔记格式、高亮颜色、内容长度和范围过滤
- 🖱️ **批量导出**: 右键菜单支持导出多个选中项
- ✅ **导出预览**: 保存前测试和预览导出内容
- 🌍 **多语言**: 支持英文和中文界面

## 安装

### 前置要求

- Zotero 7 或 Zotero 8
- Anki 导出需要: 安装 [Anki](https://apps.ankiweb.net/) 和 [AnkiConnect](https://ankiweb.net/shared/info/2055492159) 插件
- 欧路词典导出需要: 安装[欧路词典](https://www.eudic.net/)桌面版应用

### 安装插件

1. 从 [Releases](https://github.com/Dagwbl/zotero-note-export/releases) 下载最新的 `.xpi` 文件
2. 在 Zotero 中，点击 `工具` → `插件`
3. 点击齿轮图标并选择 `Install Add-on From File...`
4. 选择下载的 `.xpi` 文件
5. 重启 Zotero

## 配置

### Anki 设置

1. 在 Anki 中安装 [AnkiConnect](https://ankiweb.net/shared/info/2055492159) 插件
2. 重启 Anki
3. 在 Zotero 中，进入 `编辑` → `首选项` → `笔记导出`
4. 配置 Anki 设置:
   - **Anki API 地址**: 默认为 `http://localhost:8765` (如使用远程 Anki 需修改)
   - **Anki 卡组**: 选择要导出到的卡组
   - **笔记类型**: 选择词汇卡片的笔记类型

### 欧路词典设置

1. 安装欧路词典桌面版应用
2. 在 Zotero 首选项 → 笔记导出中:
   - **欧路词典 API**: 配置连接设置
   - **生词本**: 选择目标生词本

### 导出设置

配置如何提取和格式化词汇:

- **笔记格式过滤**: 选择要处理的笔记类型 (markdown、HTML、纯文本)
- **高亮颜色**: 按特定高亮颜色过滤 (黄色、绿色、蓝色等)
- **内容长度**: 设置词汇的最小/最大字数
- **范围**: 选择要包含的项目 (当前分类、文库、选中项)

## 使用方法

### 从右键菜单导出

1. 在 Zotero 文库中选择一个或多个项目
2. 右键点击并选择 `导出词汇到 Anki` 或 `导出词汇到欧路词典`
3. 查看提取的词汇预览
4. 点击 `导出` 发送到目标应用

### 从菜单导出

1. 进入 `工具` → `笔记导出`
2. 配置导出设置
3. 点击 `测试导出` 预览结果
4. 点击 `立即导出` 完成导出

### 词汇提取

插件会查找:
- 笔记中的高亮文本
- 在指定长度范围内的单词
- 匹配配置过滤器的内容
- 在选定范围内的笔记

## 开发

### 从源码构建

```bash
git clone https://github.com/Dagwbl/zotero-note-export.git
cd zotero-note-export
npm install
npm run build
```

### 开发模式

```bash
npm start
```

这将构建插件并启动 Zotero，文件更改时自动重新加载。

### 测试

```bash
npm test
```

## 贡献

欢迎贡献！请随时提交 Pull Request。

## 许可证

AGPL-3.0-or-later

## 致谢

- 基于 [Zotero Plugin Template](https://github.com/windingwind/zotero-plugin-template) 构建
- 使用 [Zotero Plugin Toolkit](https://github.com/windingwind/zotero-plugin-toolkit)
- 受 Zotero 社区优秀插件的启发

## 支持

如果遇到任何问题或有建议:
- 在 [GitHub Issues](https://github.com/Dagwbl/zotero-note-export/issues) 上提交问题
- 查看[文档](https://github.com/Dagwbl/zotero-note-export#readme)

## 更新日志

### 0.1.0 (初始版本)
- 基本的笔记词汇提取功能
- 通过 AnkiConnect 导出到 Anki
- 欧路词典集成导出
- 可自定义的过滤器和设置
- 批量导出右键菜单
- 英文和中文语言支持
