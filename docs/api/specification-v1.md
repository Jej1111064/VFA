# VFA 数据接口规范 v1.1

## 概述

VFA 采用一切皆数据的设计理念。AI 只需构造一个 JSON 结构描述整个视频，引擎负责解析和执行。没有任何方法调用，只有数据声明。

## 设计原则

### 对外事件，对内状态

VFA 的时间线采用双重设计：

- **对外接口（JSON）**：事件驱动。AI 在某个时间点发出指令，描述“发生什么”。
- **内部实现（引擎）**：状态系统。引擎在每一帧计算所有元素的当前状态，通过时间插值和冲突规则得出确定性的画面。

这使得 AI 编写直观，引擎执行精确。

### 后发覆盖规则

当同一元素在同一时间段收到多条冲突指令时，**后触发的指令覆盖先触发的指令**。如需叠加效果，请使用 group 嵌套或自定义关键帧。

## 顶层结构

```json
{
    "version": "1.1",
    "meta": {},
    "canvas": {},
    "resources": [],
    "timeline": [],
    "camera": {},
    "audio": {}
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| version | string | 是 | 数据格式版本号 |
| meta | object | 否 | 元信息 |
| canvas | object | 是 | 画布设置 |
| resources | array | 否 | 资源清单 |
| timeline | array | 是 | 时间线（核心） |
| camera | object | 否 | 相机设置 |
| audio | object | 否 | 音频设置 |

## meta 元信息

```json
{
    "title": "我的第一个VFA视频",
    "description": "这是一个示例视频",
    "author": "AI",
    "created_at": "2026-12-06T10:00:00"
}
```

## canvas 画布

```json
{
    "width": 1920,
    "height": 1080,
    "fps": 30,
    "duration": 10.0,
    "background": {
        "type": "solid",
        "color": "#1a1a2e"
    }
}
```

**background.type 取值：**

| 值 | 说明 |
|----|------|
| solid | 纯色背景 |
| gradient | 渐变色背景 |
| image | 图片背景 |
| video | 视频背景 |

**gradient 示例：**

```json
{
    "type": "gradient",
    "colors": ["#1a1a2e", "#16213e", "#0f3460"],
    "angle": 45
}
```

## resources 资源

```json
[
    {
        "id": "bgm_001",
        "type": "audio",
        "src": "https://example.com/bgm.mp3"
    },
    {
        "id": "font_noto",
        "type": "font",
        "src": "https://example.com/NotoSansSC.ttf",
        "family": "Noto Sans SC"
    },
    {
        "id": "img_logo",
        "type": "image",
        "src": "https://example.com/logo.png"
    },
    {
        "id": "model_robot",
        "type": "3d_model",
        "src": "https://example.com/robot.glb"
    }
]
```

**type 取值：** audio | font | image | video | 3d_model

## elements 元素

元素不直接在顶层声明，而是通过时间线的 add_element 操作添加到画布中。

### 通用字段

所有元素共享以下字段：

```json
{
    "id": "el_001",
    "type": "rect",
    "visible": true,
    "position": {"x": 0, "y": 0, "z": 0},
    "rotation": {"x": 0, "y": 0, "z": 0},
    "scale": {"x": 1.0, "y": 1.0, "z": 1.0},
    "anchor": "center",
    "pivot": {"x": 0.5, "y": 0.5},
    "opacity": 1.0,
    "blend_mode": "normal",
    "z_index": 0
}
```

### rect 矩形

```json
{
    "type": "rect",
    "width": 200,
    "height": 150,
    "corner_radius": [0, 0, 0, 0],
    "fill": {"type": "solid", "color": "#e94560"},
    "stroke": {"width": 2, "color": "#ffffff", "dash": null}
}
```

### circle 圆形

```json
{
    "type": "circle",
    "radius": 50,
    "fill": {"type": "solid", "color": "#0f3460"},
    "stroke": {"width": 0}
}
```

### polygon 多边形

```json
{
    "type": "polygon",
    "points": [
        {"x": 0, "y": -50},
        {"x": 43, "y": 25},
        {"x": -43, "y": 25}
    ],
    "closed": true,
    "fill": {"type": "solid", "color": "#533483"}
}
```

### star 星形

```json
{
    "type": "star",
    "points": 5,
    "outer_radius": 50,
    "inner_radius": 20,
    "fill": {"type": "solid", "color": "#ffd700"}
}
```

### text 文字

```json
{
    "type": "text",
    "content": "你好，世界",
    "font": {
        "family": "Noto Sans SC",
        "size": 48,
        "weight": "normal",
        "style": "normal",
        "line_height": 1.5,
        "letter_spacing": 0,
        "align": "center"
    },
    "fill": {"type": "solid", "color": "#ffffff"},
    "max_width": null
}
```

### image 图片

```json
{
    "type": "image",
    "resource_id": "img_logo",
    "fit": "contain",
    "flip": {"x": false, "y": false}
}
```

### video 视频

```json
{
    "type": "video",
    "resource_id": "vid_001",
    "clip": {"start": 0.0, "end": 5.0},
    "speed": 1.0,
    "loop": false,
    "volume": 1.0,
    "muted": false
}
```

### svg 矢量图形

SVG 元素允许 AI 直接在 JSON 中嵌入任意矢量图形，无需外部导入。

```json
{
    "type": "svg",
    "content": "<svg viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'><path d='M10 80 C 40 10, 65 10, 95 80' stroke='#e94560' stroke-width='3' fill='none'/></svg>",
    "fit": "contain",
    "preserve_aspect_ratio": true
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| content | string | 是 | 完整的 SVG 代码 |
| fit | string | 否 | contain / cover / fill，默认 contain |
| preserve_aspect_ratio | bool | 否 | 是否保持宽高比，默认 true |

**安全说明：** 引擎在解析 SVG 时会自动过滤以下不安全内容：
- `<script>` 标签及其内容
- 外部资源引用（`href="http://..."`、`xlink:href` 指向外部地址）
- `onload`、`onclick` 等事件处理器
- `javascript:` 伪协议

SVG 元素同样支持所有通用变换（position、rotation、scale、opacity），引擎会在渲染时将 SVG 视为普通元素进行合成。

### model_3d 3D 模型

```json
{
    "type": "model_3d",
    "resource_id": "model_robot",
    "animation": "idle",
    "lighting": true,
    "cast_shadow": true,
    "receive_shadow": true
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resource_id | string | 是 | 引用 resources 中的 3d_model 资源 |
| animation | string | 否 | 模型内置动画名称，null 为静态 |
| lighting | bool | 否 | 是否受光照影响，默认 true |
| cast_shadow | bool | 否 | 是否投射阴影，默认 true |
| receive_shadow | bool | 否 | 是否接收阴影，默认 true |

### group 组

```json
{
    "type": "group",
    "children": ["el_001", "el_002"],
    "clipped": false
}
```

## timeline 时间线

时间线是整个视频的核心。它是一个有序数组，每个元素是一条操作指令。

### 通用指令结构

```json
{
    "time": 0.0,
    "action": "add_element",
    "target": null,
    "duration": 0.0,
    "easing": "linear",
    "data": {}
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| time | number | 是 | 触发时间（秒） |
| action | string | 是 | 操作类型 |
| target | string | 否 | 操作目标元素 ID，部分操作需要 |
| duration | number | 否 | 持续时间，0为瞬间 |
| easing | string/object | 否 | 缓动函数 |
| data | object | 是 | 操作参数 |

**冲突规则：** 当同一 target 在同一时间段收到多条指令时，**后触发的指令覆盖先触发的指令**。引擎按 time 升序依次应用指令，后执行的指令取代前一个指令对同一属性的控制权。

### 操作类型一览

| 操作 | 说明 |
|------|------|
| add_element | 添加元素到画布 |
| remove_element | 移除元素 |
| update_element | 更新元素属性 |
| animate | 执行预设动画 |
| clear_canvas | 清空画布 |
| camera_move | 相机运动 |
| audio_play | 播放音频 |
| audio_stop | 停止音频 |
| audio_volume | 调整音量 |
| wait | 等待 |

### add_element 添加元素

```json
{
    "time": 0.0,
    "action": "add_element",
    "data": {
        "element": { ... }
    }
}
```

### remove_element 移除元素

```json
{
    "time": 5.0,
    "action": "remove_element",
    "target": "el_001",
    "duration": 0.3,
    "easing": "ease_in",
    "data": {}
}
```

### update_element 更新元素

```json
{
    "time": 2.0,
    "action": "update_element",
    "target": "el_001",
    "duration": 1.5,
    "easing": "ease_in_out",
    "data": {
        "type": "morph",
        "params": {}
    }
}
```

**update_element.type 取值：**

| type | 说明 | params 示例 |
|------|------|-------------|
| move | 移动 | {"to": {"x": 300, "y": 0, "z": 0}} |
| scale | 缩放 | {"to": {"x": 1.5, "y": 1.5, "z": 1.0}} |
| rotate | 旋转 | {"to": {"x": 0, "y": 0, "z": 90}} |
| morph | 形变 | {"to_type": "circle", "radius": 40} |
| recolor | 变色 | {"to": "#ff0000"} |
| fade | 透明度 | {"to": 0.0} |
| resize | 改变尺寸 | {"width": 200, "height": 100} |
| skew | 倾斜 | {"x": 30, "y": 0} |
| flip | 翻转 | {"x": true} |
| filter | 滤镜 | {"type": "blur", "radius": 5} |
| replace | 替换内容 | {"content": "新文字"} |
| mask | 遮罩 | {"type": "circle", "params": {...}} |
| shadow | 阴影 | {"offset": {"x": 5, "y": 5}, "blur": 10} |
| position | 设置位置 | {"x": 100, "y": 200, "z": 0} |
| opacity | 设置透明度 | {"to": 0.5} |

### animate 预设动画

```json
{
    "time": 0.5,
    "action": "animate",
    "target": "el_001",
    "duration": 1.0,
    "easing": "ease_out",
    "data": {
        "type": "entry",
        "effect": "fade_in",
        "params": {}
    }
}
```

**animate.type 取值：**

| type | 说明 |
|------|------|
| entry | 入场动画 |
| exit | 出场动画 |
| loop | 循环动画 |
| path | 路径动画 |
| custom | 自定义关键帧动画 |

**entry 入场动画 effect 取值：** fade_in, slide_in_left, slide_in_right, slide_in_top, slide_in_bottom, zoom_in, bounce_in, rotate_in, wipe_in

**exit 出场动画 effect 取值：** fade_out, slide_out_left, slide_out_right, slide_out_top, slide_out_bottom, zoom_out, bounce_out, rotate_out

**loop 循环动画 effect 取值：** pulse, shake, breath, spin, wave, glow

**path 路径动画示例：**

```json
{
    "type": "path",
    "effect": "bezier",
    "params": {
        "points": [
            {"x": 0, "y": 0, "z": 0},
            {"x": 100, "y": -50, "z": 0},
            {"x": 200, "y": 0, "z": 0}
        ],
        "closed": false,
        "auto_rotate": true
    }
}
```

**custom 自定义动画示例：**

```json
{
    "type": "custom",
    "params": {
        "keyframes": [
            {"t": 0.0, "opacity": 0.0, "scale": {"x": 0.5, "y": 0.5, "z": 1.0}},
            {"t": 0.3, "opacity": 1.0, "scale": {"x": 1.2, "y": 1.2, "z": 1.0}},
            {"t": 0.6, "opacity": 1.0, "scale": {"x": 1.0, "y": 1.0, "z": 1.0}},
            {"t": 1.0, "opacity": 0.0, "scale": {"x": 0.8, "y": 0.8, "z": 1.0}}
        ]
    }
}
```

### clear_canvas 清空画布

```json
{
    "time": 4.0,
    "action": "clear_canvas",
    "duration": 0.5,
    "easing": "ease_in",
    "data": {
        "exclude": ["el_bg"]
    }
}
```

### camera_move 相机运动

```json
{
    "time": 1.0,
    "action": "camera_move",
    "duration": 3.0,
    "easing": "ease_in_out",
    "data": {
        "position": {"x": 200, "y": 50, "z": -1200},
        "rotation": {"x": 5, "y": 15, "z": 0},
        "fov": 45
    }
}
```

### audio_play 播放音频

```json
{
    "time": 0.0,
    "action": "audio_play",
    "data": {
        "resource_id": "bgm_001",
        "volume": 0.8,
        "fade_in": 1.0,
        "loop": false
    }
}
```

### audio_stop 停止音频

```json
{
    "time": 8.0,
    "action": "audio_stop",
    "duration": 2.0,
    "data": {
        "resource_id": "bgm_001",
        "fade_out": true
    }
}
```

### audio_volume 调整音量

```json
{
    "time": 3.0,
    "action": "audio_volume",
    "duration": 1.0,
    "easing": "linear",
    "data": {
        "resource_id": "bgm_001",
        "to": 0.3
    }
}
```

### wait 等待

```json
{
    "time": 2.0,
    "action": "wait",
    "duration": 1.5,
    "data": {}
}
```

## easing 缓动函数

### 预定义缓动

| 名称 | 说明 |
|------|------|
| linear | 线性 |
| ease_in | 淡入 |
| ease_out | 淡出 |
| ease_in_out | 淡入淡出 |
| elastic_in | 弹性淡入 |
| elastic_out | 弹性淡出 |
| bounce_in | 弹跳淡入 |
| bounce_out | 弹跳淡出 |
| back_in | 回退淡入 |
| back_out | 回退淡出 |

### 自定义贝塞尔

```json
{
    "easing": {"bezier": [0.25, 0.1, 0.25, 1.0]}
}
```

## camera 相机

```json
{
    "position": {"x": 0, "y": 0, "z": -1000},
    "rotation": {"x": 0, "y": 0, "z": 0},
    "fov": 45,
    "near": 0.1,
    "far": 10000,
    "depth_of_field": {
        "enabled": false,
        "focus_distance": 500,
        "aperture": 0.1
    }
}
```

## audio 音频

```json
{
    "master_volume": 1.0,
    "tracks": []
}
```

## 完整示例

```json
{
    "version": "1.1",
    "meta": {
        "title": "VFA 演示视频",
        "description": "展示基本功能和 SVG 嵌入的示例"
    },
    "canvas": {
        "width": 1920,
        "height": 1080,
        "fps": 30,
        "duration": 14.0,
        "background": {
            "type": "gradient",
            "colors": ["#1a1a2e", "#16213e"],
            "angle": 135
        }
    },
    "resources": [
        {
            "id": "bgm",
            "type": "audio",
            "src": "resources/audio/bgm.mp3"
        }
    ],
    "timeline": [
        {
            "time": 0.0,
            "action": "audio_play",
            "data": {
                "resource_id": "bgm",
                "volume": 0.7,
                "fade_in": 1.0
            }
        },
        {
            "time": 0.0,
            "action": "add_element",
            "data": {
                "element": {
                    "id": "title",
                    "type": "text",
                    "content": "Hello VFA",
                    "position": {"x": 0, "y": 280, "z": 0},
                    "font": {
                        "family": "Arial",
                        "size": 64,
                        "weight": "bold"
                    },
                    "fill": {"type": "solid", "color": "#ffffff"}
                }
            }
        },
        {
            "time": 0.0,
            "action": "add_element",
            "data": {
                "element": {
                    "id": "subtitle",
                    "type": "text",
                    "content": "Video For AI",
                    "position": {"x": 0, "y": 220, "z": 0},
                    "font": {
                        "family": "Arial",
                        "size": 28
                    },
                    "fill": {"type": "solid", "color": "#8899aa"},
                    "opacity": 0.0
                }
            }
        },
        {
            "time": 0.0,
            "action": "add_element",
            "data": {
                "element": {
                    "id": "logo_svg",
                    "type": "svg",
                    "content": "<svg viewBox='0 0 240 260' xmlns='http://www.w3.org/2000/svg'><defs><linearGradient id='g' x1='0%' y1='0%' x2='100%' y2='100%'><stop offset='0%' stop-color='#e94560'/><stop offset='100%' stop-color='#0f3460'/></linearGradient></defs><circle cx='105' cy='130' r='110' fill='url(#g)' opacity='0.15'/><path d='M85 170 L105 210 L125 170' fill='none' stroke='#e94560' stroke-width='4' stroke-linecap='round' stroke-linejoin='round'/><path d='M105 160 L105 90' fill='none' stroke='#e94560' stroke-width='4' stroke-linecap='round'/><path d='M70 110 L115 75 L145 98' fill='none' stroke='#0f3460' stroke-width='4' stroke-linecap='round' stroke-linejoin='round'/></svg>",
                    "position": {"x": 400, "y": 0, "z": 0},
                    "scale": {"x": 0.8, "y": 0.8, "z": 1.0}
                }
            }
        },
        {
            "time": 0.5,
            "action": "animate",
            "target": "title",
            "duration": 1.0,
            "easing": "ease_out_back",
            "data": {
                "type": "entry",
                "effect": "slide_in_left"
            }
        },
        {
            "time": 1.2,
            "action": "animate",
            "target": "subtitle",
            "duration": 0.8,
            "easing": "ease_out",
            "data": {
                "type": "entry",
                "effect": "fade_in"
            }
        },
        {
            "time": 1.5,
            "action": "animate",
            "target": "logo_svg",
            "duration": 1.2,
            "easing": "ease_out",
            "data": {
                "type": "entry",
                "effect": "zoom_in"
            }
        },
        {
            "time": 3.0,
            "action": "update_element",
            "target": "logo_svg",
            "duration": 3.0,
            "easing": "linear",
            "data": {
                "type": "rotate",
                "params": {"to": {"x": 0, "y": 0, "z": 720}}
            }
        },
        {
            "time": 4.0,
            "action": "animate",
            "target": "title",
            "duration": 2.0,
            "easing": "ease_in_out",
            "data": {
                "type": "loop",
                "effect": "breath",
                "params": {"intensity": 0.05}
            }
        },
        {
            "time": 6.0,
            "action": "update_element",
            "target": "logo_svg",
            "duration": 2.0,
            "easing": "ease_in_out",
            "data": {
                "type": "move",
                "params": {"to": {"x": 450, "y": -80, "z": 0}}
            }
        },
        {
            "time": 8.0,
            "action": "camera_move",
            "duration": 3.0,
            "easing": "ease_in_out",
            "data": {
                "position": {"x": 600, "y": 0, "z": -900},
                "rotation": {"x": 0, "y": 15, "z": 0},
                "fov": 35
            }
        },
        {
            "time": 11.0,
            "action": "animate",
            "target": "title",
            "duration": 0.6,
            "easing": "ease_in",
            "data": {
                "type": "exit",
                "effect": "fade_out"
            }
        },
        {
            "time": 11.5,
            "action": "animate",
            "target": "subtitle",
            "duration": 0.6,
            "easing": "ease_in",
            "data": {
                "type": "exit",
                "effect": "fade_out"
            }
        },
        {
            "time": 12.0,
            "action": "animate",
            "target": "logo_svg",
            "duration": 1.0,
            "easing": "ease_in",
            "data": {
                "type": "exit",
                "effect": "zoom_out"
            }
        },
        {
            "time": 13.5,
            "action": "audio_stop",
            "duration": 0.5,
            "data": {
                "resource_id": "bgm",
                "fade_out": true
            }
        }
    ],
    "camera": {
        "position": {"x": 0, "y": 0, "z": -1000},
        "fov": 45
    },
    "audio": {
        "master_volume": 1.0
    }
}
```

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.0 | 2026-12-06 | 初始版本 |
| 1.1 | 2026-12-06 | ue → update_element；target 统一置于指令顶层；scale 增加 z 维度；新增 model_3d 元素类型；明确后发覆盖冲突规则；加入 SVG 安全说明；补充事件/状态系统设计原则 |
