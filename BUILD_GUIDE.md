# 🔧 TipTool 构建和打包指南

## 📋 前置要求

在开始之前，请确保已安装：
- **Node.js**: v16.0 或更高版本
- **npm**: v7.0 或更高版本（通常随 Node.js 一起安装）
- **Git**: 用于版本控制（可选）

检查版本：
```bash
node --version
npm --version
```

## 🛠️ 完整构建流程

### 步骤 1: 安装依赖

```bash
npm install
```

**预计时间**: 3-5 分钟（首次安装）

**可能的问题**：
- 如果网络慢，已配置国内镜像（.npmrc）
- 如果失败，尝试：`npm cache clean --force` 然后重新安装

### 步骤 2: 编译 TypeScript

编译 Electron 主进程：
```bash
npm run build:electron
```

这会将 `electron/` 目录下的 TypeScript 文件编译到 `dist/` 目录。

### 步骤 3: 构建 React 前端

```bash
npm run build:react
```

这会将 `src/` 目录下的代码打包到 `dist/renderer/` 目录。

### 步骤 4: 打包应用

#### Windows 平台

```bash
npm run package
```

**输出位置**: `release/` 目录
**输出文件**: 
- `TipTool-1.0.0.exe` - 安装程序
- `TipTool-1.0.0-win-unpacked/` - 免安装版本

#### 自定义打包配置

如需修改，编辑 `electron-builder.json`：

```json
{
  "win": {
    "target": [
      {
        "target": "nsis",     // 安装程序类型
        "arch": ["x64"]       // 架构：x64, ia32, arm64
      }
    ]
  }
}
```

## 🚀 一键构建

完整的构建+打包命令：

```bash
npm run build
```

这等同于：
```bash
npm run build:react && npm run build:electron && electron-builder
```

## 📦 打包配置详解

### NSIS 安装程序配置

在 `electron-builder.json` 中：

```json
{
  "nsis": {
    "oneClick": false,                          // 非一键安装
    "allowToChangeInstallationDirectory": true,  // 允许选择安装目录
    "createDesktopShortcut": true,              // 创建桌面快捷方式
    "createStartMenuShortcut": true,            // 创建开始菜单快捷方式
    "shortcutName": "TipTool"                   // 快捷方式名称
  }
}
```

### 跨平台打包

#### macOS
需要在 macOS 系统上打包：
```bash
npm run package
```
输出：`TipTool-1.0.0.dmg`

#### Linux
需要在 Linux 系统上打包：
```bash
npm run package
```
输出：`TipTool-1.0.0.AppImage`

## 🐛 常见问题

### 问题 1: 编译失败

**错误**: `Cannot find module 'typescript'`

**解决**:
```bash
npm install --save-dev typescript
```

### 问题 2: 打包失败 - electron-builder 错误

**错误**: `Cannot download electron binary`

**解决**:
1. 检查 `.npmrc` 文件中的镜像配置
2. 或手动下载：
```bash
npm install electron --verbose
```

### 问题 3: 图标缺失

**错误**: `Application icon is not set`

**解决**:
1. 在 `assets/` 目录添加图标文件：
   - Windows: `icon.ico` (256x256)
   - macOS: `icon.png` (1024x1024)
   - Linux: `icon.png` (512x512)

2. 更新 `electron-builder.json`:
```json
{
  "win": {
    "icon": "assets/icon.ico"
  }
}
```

### 问题 4: 打包体积过大

**问题**: 打包后超过 200MB

**优化方案**:
1. 添加 `files` 配置，只包含必要文件
2. 启用 asar 压缩（已默认启用）
3. 排除开发依赖

在 `electron-builder.json` 中：
```json
{
  "files": [
    "dist/**/*",
    "package.json"
  ]
}
```

## 📊 构建产物说明

### dist/ 目录结构

```
dist/
├── main.js           # Electron 主进程
├── preload.js        # 预加载脚本
└── renderer/         # React 前端
    ├── index.html
    ├── assets/
    └── ...
```

### release/ 目录结构

```
release/
├── TipTool-1.0.0.exe              # Windows 安装程序
├── TipTool-1.0.0-win-unpacked/    # 免安装版本
│   ├── TipTool.exe
│   ├── resources/
│   └── ...
└── builder-debug.yml              # 构建日志
```

## 🎯 生产环境优化

### 1. 启用代码混淆

安装并配置 Terser:
```bash
npm install --save-dev terser
```

### 2. 压缩资源

在 `vite.config.ts` 中：
```typescript
export default defineConfig({
  build: {
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true  // 移除 console.log
      }
    }
  }
})
```

### 3. 分析打包大小

```bash
npm install --save-dev webpack-bundle-analyzer
```

## 🔐 代码签名（可选）

### Windows 代码签名

需要证书文件（.pfx）：

```json
{
  "win": {
    "certificateFile": "path/to/cert.pfx",
    "certificatePassword": "your-password"
  }
}
```

### macOS 代码签名

需要 Apple Developer 账号：

```json
{
  "mac": {
    "identity": "Developer ID Application: Your Name (TEAMID)"
  }
}
```

## 📝 发布检查清单

打包发布前，请确认：

- [ ] 所有功能测试通过
- [ ] 版本号已更新（package.json）
- [ ] README 文档已更新
- [ ] 清理了开发日志和调试代码
- [ ] 图标文件已准备
- [ ] 测试了安装和卸载流程
- [ ] 检查了打包体积
- [ ] 准备了更新日志

## 🚢 自动化构建（CI/CD）

### GitHub Actions 示例

创建 `.github/workflows/build.yml`:

```yaml
name: Build

on:
  push:
    tags:
      - 'v*'

jobs:
  build:
    runs-on: windows-latest
    
    steps:
    - uses: actions/checkout@v2
    - uses: actions/setup-node@v2
      with:
        node-version: '18'
    
    - run: npm install
    - run: npm run build
    
    - uses: actions/upload-artifact@v2
      with:
        name: TipTool-Windows
        path: release/*.exe
```

## 📈 版本管理

### 更新版本号

```bash
npm version patch  # 1.0.0 -> 1.0.1
npm version minor  # 1.0.0 -> 1.1.0
npm version major  # 1.0.0 -> 2.0.0
```

这会自动更新 `package.json` 中的版本号。

## 💡 性能优化建议

1. **预编译**: 使用 TypeScript 增量编译
2. **缓存**: 启用 Vite 的构建缓存
3. **并行**: 使用多核编译（默认已启用）
4. **排除**: 只打包必要的依赖

## 🎓 学习资源

- [Electron Builder 文档](https://www.electron.build/)
- [Vite 构建优化](https://vitejs.dev/guide/build.html)
- [TypeScript 编译选项](https://www.typescriptlang.org/tsconfig)

---

**提示**: 首次打包可能需要下载额外的依赖，请耐心等待！

🎉 **祝打包顺利！**

