# HelloSir

> 基于 **Cocos Creator 2.4.5** 的项目示例 / 游戏工程模板。

## ✨ 项目简介

**HelloSir** 是一个使用 **Cocos Creator 2.4.5** 构建的示例项目，用于展示 Cocos Creator 在 2.x 版本下的典型工程结构、开发方式以及常见约定。

适合用于：

* 🎮 休闲 / 棋牌游戏 / 小游戏项目
* 🧱 作为新 Cocos Creator 2.x 项目的基础模板
* 📚 学习和回顾 Creator 2.4.x 的工程组织方式

## 🧩 引擎版本

* **Cocos Creator**: `2.4.5`
* **Node.js**: 建议 `>= 10.x`

> ⚠️ 本项目不保证兼容 Cocos Creator 3.x

## 📁 项目结构说明

```text
HelloSir/
├─ assets/                # 游戏资源与脚本（核心目录）
│  ├─ scripts/            # 业务脚本 / 逻辑代码
│  ├─ scenes/             # 场景文件（.fire）
│  ├─ prefabs/            # 预制体
│  ├─ resources/          # resources.load 可动态加载资源
│  └─ textures/           # 图片 / 图集
│
├─ library/               # 本地缓存（自动生成，可删除）
├─ local/                 # 本地编辑器配置
├─ settings/              # 项目设置
├─ temp/                  # 临时文件（自动生成）
├─ build/                 # 构建输出目录
├─ package.json           # 项目依赖配置
└─ README.md              # 项目说明（当前文件）
```

## 🚀 启动项目

### 1. 克隆仓库

```bash
git clone https://github.com/yourname/HelloSir.git
```

### 2. 使用 Cocos Creator 打开

1. 启动 **Cocos Creator 2.4.5**
2. 点击「打开其他项目」
3. 选择 `HelloSir` 项目根目录

### 3. 运行预览

* 点击编辑器顶部 ▶ 运行按钮
* 或选择目标平台进行构建（Web / Android / iOS 等）

## 🧠 开发约定（示例）

* 脚本统一使用 **TypeScript / JavaScript（按项目实际）**
* 场景入口统一放在 `assets/scenes`
* 公共工具脚本放在 `assets/scripts/utils`
* UI 相关逻辑按模块拆分，避免脚本过大

## 📖 示例代码

```ts
const { ccclass, property } = cc._decorator;

@ccclass
export default class HelloSir extends cc.Component {
  start () {
    cc.log('Hello, Sir!');
  }
}
```

## ⚙️ 构建说明

* Web: 构建后输出到 `build/web-mobile` 或 `build/web-desktop`
* 原生平台：请确保已正确配置 Android / iOS 环境

## ❗ 注意事项

* `library / temp / build` 目录不建议提交到仓库
* 升级 Creator 版本前请做好完整备份

## 🤝 贡献指南

1. Fork 本仓库
2. 新建分支（`feature/xxx`）
3. 提交代码并保持结构清晰
4. 提交 Pull Request

## 📄 License

MIT License

---

🎮 Happy Coding with **HelloSir & Cocos Creator 2.4.5**
