# VFA - Video For AI

让 AI 用数据拍视频。

## 简介

VFA 是一个程序化视频创作框架。与传统视频编辑工具不同，VFA 将视频创作转化为**数据结构**的描述。AI 只需要构造一个 JSON，就能定义完整的视频内容——包括画面元素、动画、运镜、音频等一切。

## 核心设计

### 一切皆数据

VFA 没有复杂的 API 调用，没有类和方法。整个视频就是一个 JSON 结构：

```json
{
    "version": "1.1",
    "canvas": {"width": 1920, "height": 1080, "fps": 30, "duration": 10.0},
    "resources": [],
    "timeline": [],
    "camera": {},
    "audio": {}
}
```

AI 只需要学会构造这个 JSON，就可以生成任意复杂的视频。

### 对外事件，对内状态

时间线对外呈现为事件序列，AI 在特定时间点发出指令；引擎内部采用确定性时间采样，在每一帧计算所有元素的当前状态。

### 后发覆盖

当同一元素在同一时间段收到多条冲突指令时，后触发的指令覆盖先触发的指令。规则简单可预测，便于 AI 理解和调试。

### 原生 SVG 支持

AI 可以直接在 JSON 中嵌入 SVG 矢量图形，引擎自动过滤不安全内容，无需外部导入。

```json
{
    "type": "svg",
    "content": "<svg viewBox='0 0 100 100'>...</svg>"
}
```

## 三层架构

| 语言 | 层级 | 作用 |
|------|------|------|
| Python | 业务逻辑层 | 场景编排、运镜控制，AI 直接编写 |
| Rust | 胶水层 | 安全封装、FFI 桥接，保证内存安全 |
| C/C++ | 核心引擎层 | 渲染管线、GPU 加速，性能拉满 |

## 项目结构

```
vfa/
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
│   ├── specification-v1.md  # 数据接口规范
│   └── README.md
├── tests/             # 测试
├── LICENSE
└── README.md
```

## 快速开始

1. 编写一个 JSON 视频描述文件
2. 运行 `vfa run your_video.json`
3. 等待渲染完成，输出 MP4

详细的数据接口规范见 [specification-v1.md](specification-v1.md)。

## 路线图

- [x] 项目基础框架搭建
- [x] 数据接口规范 v1.1
- [ ] C/C++ 核心引擎：场景管理和渲染管线
- [ ] Rust 胶水层：FFI 绑定和 PyO3 接口
- [ ] Python 业务层：数据解析和调度
- [ ] 资源库：素材管理与加载
- [ ] 插件系统：接口规范与示例
- [ ] 文档与教程

## 许可证

MIT
