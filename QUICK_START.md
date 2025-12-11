# 🚀 TipTool 快速启动指南

## 📦 第一步：安装依赖

在项目根目录打开终端，执行：

```bash
npm install
```

> 💡 提示：首次安装可能需要几分钟，请耐心等待。

## 🎯 第二步：启动开发服务器

```bash
npm run dev
```

这个命令会：
1. 启动 Vite 开发服务器（React UI）
2. 启动 Electron 应用窗口

> ⚠️ 注意：首次启动时，Vite 会先编译前端代码，然后 Electron 窗口才会打开。

## ✨ 应用功能一览

### 主要功能
- ✅ **添加任务**：在输入框输入内容，按 Enter 或点击"添加"按钮
- ✅ **完成任务**：点击任务左侧的圆圈标记完成
- ✅ **未完成/已完成分区**：自动分类管理
- ✅ **48小时自动清理**：已完成任务会在48小时后自动从列表移除
- ✅ **历史记录**：永久保存所有任务（包括已清理的）

### 窗口控制
- 📌 **窗口置顶**：在设置中开启，窗口始终在最前
- 👁️ **透明度调节**：在设置中滑动调整窗口透明度
- 🖱️ **拖动窗口**：点击标题栏可以拖动窗口位置

### 键盘快捷键
- `Enter` - 快速添加任务
- `Ctrl/Cmd + ,` - 打开设置
- `Ctrl/Cmd + H` - 打开历史记录
- `ESC` - 关闭弹窗/面板

## 🛠️ 其他命令

### 仅编译前端
```bash
npm run build:react
```

### 仅编译 Electron 主进程
```bash
npm run build:electron
```

### 打包应用（生成可执行文件）
```bash
npm run package
```

打包完成后，可执行文件在 `release/` 目录下。

## 📂 项目结构

```
TipTool/
├── electron/           # Electron 主进程代码
│   ├── main.ts        # 主进程入口
│   └── preload.ts     # 预加载脚本
├── src/               # React 前端代码
│   ├── components/    # UI 组件
│   ├── hooks/         # 自定义 Hooks
│   ├── utils/         # 工具函数
│   ├── types.ts       # TypeScript 类型定义
│   ├── App.tsx        # 主应用组件
│   └── main.tsx       # 前端入口
├── assets/            # 资源文件（图标等）
├── dist/              # 编译输出目录
├── release/           # 打包输出目录
└── package.json       # 项目配置
```

## 📊 数据存储位置

应用数据自动保存在系统用户目录：

- **Windows**: `%APPDATA%/tiptool/tiptool-data.json`
- **macOS**: `~/Library/Application Support/tiptool/tiptool-data.json`
- **Linux**: `~/.config/tiptool/tiptool-data.json`

## 🎨 UI 特点

- 🌈 渐变色标题栏（蓝色到紫色）
- 💫 流畅的动画过渡效果
- 🎯 现代化的交互反馈
- 📱 响应式布局设计
- 🌟 优雅的空状态提示

## 🐛 常见问题

### Q: 窗口没有出现？
A: 等待几秒钟，Vite 可能还在编译。检查终端是否有错误信息。

### Q: 依赖安装失败？
A: 尝试清理缓存：`npm cache clean --force`，然后重新 `npm install`。

### Q: 如何重置所有数据？
A: 删除上述数据存储位置的 `tiptool-data.json` 文件。

### Q: 能否修改窗口大小？
A: 可以！窗口边缘可以拖动调整大小，设置会自动保存。

## 🔧 开发提示

1. **热重载**：修改 React 代码会自动刷新界面
2. **开发者工具**：开发模式下自动打开 DevTools
3. **类型检查**：使用 TypeScript 获得完整的类型提示
4. **样式开发**：使用 TailwindCSS 快速调整样式

## 📝 下一步

- 根据实际使用体验调整 UI 样式
- 添加更多自定义功能
- 优化动画效果
- 添加主题切换功能（可选）

---

💡 **提示**：开发过程中遇到任何问题，请检查终端输出的错误信息！

🎉 **祝使用愉快！**

