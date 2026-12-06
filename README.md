<p align="center">
  <img src="assets/logo.svg" alt="VFA Logo" width="200"/>
</p>

<h1 align="center">VFA - Video For AI</h1>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.9+-blue.svg" alt="Python Version"/>
  <img src="https://img.shields.io/badge/rust-1.70+-orange.svg" alt="Rust Version"/>
  <img src="https://img.shields.io/badge/c++-17+-purple.svg" alt="C++ Version"/>
  <img src="https://img.shields.io/github/license/Jej1111064/VFA" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"/>
</p>

<p align="center">
  让 AI 用代码拍视频。
</p>

---

## 目录

- [简介](#简介)
- [架构](#架构)
- [功能](#功能)
- [快速开始](#快速开始)
- [项目结构](#项目结构)
- [路线图](#路线图)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

---

## 简介

VFA 是一个程序化视频创作框架，采用三层混合架构设计。AI 通过编写 Python 脚本来控制场景元素、动画逻辑和运镜方式，底层由 Rust 和 C/C++ 提供高性能渲染能力。

区别于传统的视频剪辑工具，VFA 将视频创作转化为代码行为，让 AI 能够直接参与到视频制作的每一个环节。

## 架构


| 语言 | 层级 | 作用 |
|------|------|------|
| **Python** | 业务逻辑层 | 场景编排、运镜控制，AI 直接编写 |
| **Rust** | 胶水层 | 安全封装、FFI 桥接，保证内存安全 |
| **C/C++** | 核心引擎层 | 渲染管线、GPU 加速，性能拉满 |


**Python 上层**：AI 直接编写脚本，快速迭代，生态丰富

**Rust 中层**：通过 PyO3 为 Python 提供安全接口，封装底层 C/C++ 调用，防止内存泄漏

**C/C++ 底层**：场景管理、相机系统、动画引擎，调用 Vulkan/Metal 进行 GPU 渲染

## 功能

**场景编排**
支持在三维空间中布置几何体、文字、函数图像、坐标轴等元素。可控制物体的位置、旋转、缩放、颜色、透明度，以及入场和退出的动画时机。

**运镜控制**
通过代码定义相机的运动轨迹，实现平移、推拉、环绕、跟随等拍摄手法。支持多段运镜组合，精确控制每一帧的视角变化。

**动画系统**
内置补间动画、逐帧动画、路径动画等机制。支持多个物体同时运动，可设置缓动函数来控制动画节奏。

**资源库**
存放预设的场景模板、配色方案、字体、贴图等素材，方便 AI 在生成视频时直接引用。

**插件系统**
允许开发者扩展新的动画效果、渲染风格或交互方式，丰富视频的表现力。

## 快速开始

### 环境要求

- Python 3.9+
- Rust 1.70+
- C++17 兼容编译器
- CMake 3.20+


### 使用

将你的场景脚本放在 `examples/` 目录下，运行：

```bash
vfa run examples/my_scene.py
```

## 项目结构

```
vfa/
├── assets/            # 项目图标、截图等静态资源
├── core/              # C/C++ 核心引擎
│   ├── scene/         # 场景管理
│   ├── camera/        # 相机系统
│   ├── animation/     # 动画引擎
│   └── render/        # 渲染管线
├── bridge/            # Rust 胶水层
│   ├── ffi/           # C/C++ FFI 绑定
│   └── pyo3/          # Python 接口封装
├── vfa/               # Python 业务层
├── resources/         # 资源库
├── plugins/           # 插件系统
├── examples/          # 示例脚本
├── docs/              # 文档
├── tests/             # 测试
├── LICENSE
└── README.md
```

## 路线图

- [x] 项目基础框架搭建
- [ ] C/C++ 核心引擎：场景管理和渲染管线
- [ ] Rust 胶水层：FFI 绑定和 PyO3 接口
- [ ] Python 业务层：场景编排和运镜控制
- [ ] 资源库：素材管理与加载
- [x] 接口确立
- [ ] 插件系统：接口规范与示例
- [ ] 文档与教程

## 贡献指南

欢迎提交 Issue 和 Pull Request。

1. Fork 本仓库
2. 创建你的特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交你的修改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 打开一个 Pull Request

## 许可证

本项目采用 [MIT](LICENSE) 许可证。

---

<p align="center">
  Made with ❤️ by Jej1111064
</p>
