# 莫奈风格画像生成器 · Monet-Style Portrait Generator

把任意照片转换为克劳德·莫奈印象派风格的油画作品。纯浏览器端运行，无需后端，无需 AI 模型。

Transform any photo into an impressionist oil painting in the style of Claude Monet. Runs entirely in the browser — no backend, no AI model.

---

**作者 Author：** Crystal（思思 / Su Su）  
**日期 Date：** 2026-07-14  
**许可证 License：** [MIT](LICENSE)

---

## 目录 · Table of Contents

1. [背景 · Background](#背景--background)
2. [原理 · How It Works](#原理--how-it-works)
3. [使用方法 · Usage](#使用方法--usage)
4. [参数说明 · Parameters](#参数说明--parameters)
5. [运行说明 · Setup](#运行说明--setup)
6. [文件清单 · Files](#文件清单--files)
7. [参考文献 · References](#参考文献--references)

---

## 背景 · Background

印象派（Impressionism）是 19 世纪法国兴起的艺术运动，以克劳德·莫奈（Claude Monet, 1840–1926）为代表人物。其核心特征为：

- 短促、可见的笔触（broken brushstrokes）
- 对光影变化的强调，而非精确的形体描绘
- 色彩在画布上并置，由观者的眼睛进行"光学混合"
- 柔和的色彩过渡与朦胧的氛围感

本程序通过 **painterly rendering（笔触式渲染）** 算法模拟这一风格：用数千个半透明椭圆笔触逐层叠加，从粗到细地"描绘"原图，并在颜色空间中向莫奈常用色盘偏移。

Impressionism is a 19th-century French art movement, with Claude Monet (1840–1926) as its most celebrated figure. Its core characteristics include visible short brushstrokes, emphasis on light and color over precise form, optical color mixing, and a soft, atmospheric quality.

This program simulates the style via a **painterly rendering** algorithm: thousands of semi-transparent elliptical strokes are layered from coarse to fine to "paint" the source image, with colour shifted toward Monet's signature palette.

---

## 原理 · How It Works

### 算法流程 · Algorithm Pipeline

| 步骤 Step | 操作 Operation | 说明 Description |
|-----------|---------------|------------------|
| 1. 采样 | 读取原图像素 | 将上传图片缩放至画布尺寸，提取每个像素的 RGB 值 |
| 2. 笔触生成 | 循环 N 笔 | 每笔：随机位置 → 取样原图颜色 → 莫奈色盘偏移 → 随机抖动 → 绘制椭圆 |
| 3. 从粗到细 | 笔触半径递减 | 前 20% 的笔画半径约 12px，最后 20% 约 2.5px，模拟真人作画顺序 |
| 4. 色彩偏移 | HSL 空间混合 | 将每个取样的颜色在 HSL 空间中向最近的莫奈色盘颜色插值（混合比例 = 色彩抖动值） |
| 5. 柔光后处理 | Gaussian blur 叠加 | 将成品高斯模糊后以 35% 透明度叠回原图，模拟印象派的朦胧光感 |

### 莫奈色盘 · Monet Palette

程序内置的莫奈常用色彩（HSL 表示）：

| 色名 Name | 色调 Hue | 饱和度 Sat | 明度 Light | 来源 Source |
|-----------|---------|-----------|-----------|-------------|
| 薰衣草紫 Lavender | 250° | 0.35 | 0.75 | 《睡莲》Nymphéas |
| 鼠尾草绿 Sage | 155° | 0.20 | 0.60 | 《日本桥》Japanese Bridge |
| 池水蓝 Pond Blue | 200° | 0.30 | 0.65 | 《睡莲》Nymphéas |
| 暖金 Warm Gold | 35° | 0.40 | 0.75 | 《日出·印象》Impression, Sunrise |
| 玫瑰粉 Rose | 345° | 0.18 | 0.72 | 《吉维尼花园》Garden at Giverny |
| 深水绿 Deep Water | 170° | 0.15 | 0.55 | 《睡莲池》Water Lily Pond |
| 天蓝 Sky Blue | 210° | 0.25 | 0.70 | 《阿让特伊》Argenteuil |
| 蜜桃 Peach | 25° | 0.35 | 0.78 | 《干草堆》Haystacks |

---

## 使用方法 · Usage

### 在线使用 · Online

（待 GitHub Pages 启用后）
访问 `https://10crystal.github.io/monet-portrait-generator/`

### 本地使用 · Local

1. 下载 `index.html`
2. 双击用浏览器打开
3. 点击或拖拽一张照片到虚线框内
4. 调节参数滑块
5. 点击「重新生成」查看效果
6. 满意后点击「下载结果」保存为 PNG

### 命令行 · CLI

无需安装任何依赖，一个 HTML 文件即可运行。

```
No dependencies required. Just open index.html in any modern browser.
```

---

## 参数说明 · Parameters

| 参数 Parameter | 范围 Range | 默认 Default | 作用 Effect |
|---------------|-----------|-------------|-------------|
| 笔触数量 Strokes | 1000 – 20000 | 6000 | 笔触越多画面越精细，渲染时间越长 |
| 笔触大小 Size | 0.3 – 2.5 | 1.0 | 控制椭圆笔触的基准大小倍率 |
| 色彩抖动 Jitter | 0 – 0.4 | 0.15 | 每个笔触的颜色随机偏移量，值越高画面越"狂野" |
| 柔和度 Blur | 0 – 12 | 4 | 后处理模糊强度（px），模拟印象派朦胧感 |

### 推荐配置 · Recommended Presets

| 风格 Style | 笔触数 Strokes | 大小 Size | 抖动 Jitter | 模糊 Blur |
|-----------|---------------|----------|------------|----------|
| 精细肖像 Fine Portrait | 12000 | 1.0 | 0.10 | 3 |
| 经典印象 Classic Impression | 6000 | 1.0 | 0.15 | 4 |
| 粗犷风景 Bold Landscape | 3000 | 1.8 | 0.25 | 8 |
| 快速预览 Quick Preview | 1500 | 1.5 | 0.15 | 2 |

---

## 运行说明 · Setup

### 环境要求 · Requirements

- 任意现代浏览器（Chrome / Firefox / Safari / Edge）
- 无需 Node.js、Python 或任何服务端环境
- 无需网络连接（纯离线可用）

### 浏览器兼容性 · Browser Support

| 浏览器 Browser | 最低版本 Min Version |
|---------------|---------------------|
| Chrome | 60+ |
| Firefox | 55+ |
| Safari | 12+ |
| Edge | 79+ |

---

## 文件清单 · Files

```
monet-portrait-generator/
├── index.html          ← 主程序（双击即用）Main app (open with browser)
├── LICENSE             ← MIT 开源协议
└── README.md           ← 本文件 This file
```

---

## 参考文献 · References

1. **Monet, C.** (1906). *Nymphéas* [Oil on canvas]. Musée de l'Orangerie, Paris.  
   莫奈晚期代表作《睡莲》系列，为色彩盘的主要来源。The primary inspiration for the colour palette.

2. **Haeberli, P.** (1990). Paint by numbers: Abstract image representations. *ACM SIGGRAPH Computer Graphics*, 24(4), 207–214.  
   [DOI: 10.1145/97880.97902](https://doi.org/10.1145/97880.97902)  
   最早提出用笔触采样原图颜色的 painterly rendering 算法。The seminal paper introducing stroke-based non-photorealistic rendering.

3. **Litwinowicz, P.** (1997). Processing images and video for an impressionist effect. *Proceedings of SIGGRAPH 97*, 407–414.  
   [DOI: 10.1145/258734.258893](https://doi.org/10.1145/258734.258893)  
   印象派渲染的经典算法，引入基于图像梯度的笔触方向控制。Classic impressionist rendering algorithm with gradient-guided stroke orientation.

4. **Hertzmann, A.** (1998). Painterly rendering with curved brush strokes of multiple sizes. *Proceedings of SIGGRAPH 98*, 453–460.  
   [DOI: 10.1145/280814.280951](https://doi.org/10.1145/280814.280951)  
   多层、多尺寸弯曲笔触的 painterly rendering，为本程序"从粗到细"策略的理论基础。Multi-layered curved strokes of varying sizes — the theoretical basis for the coarse-to-fine strategy used here.

5. **Gooch, B. & Gooch, A.** (2001). *Non-Photorealistic Rendering*. A K Peters / CRC Press.  
   [ISBN: 978-1568811338](https://www.routledge.com/Non-Photorealistic-Rendering/Gooch-Gooch/p/book/9781568811338)  
   非真实感渲染（NPR）领域的权威教材。The authoritative textbook on non-photorealistic rendering.

---

## 致谢 · Acknowledgements

- 莫奈的作品进入公共领域，任何人都可以自由演绎。Monet's works are in the public domain.
- 算法参考了学术界数十年的 NPR（非真实感渲染）研究成果。The algorithm draws on decades of NPR research.
- 感谢 [PavelDoGreat/WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) 在本项目开发过程中的启发。

---

> 🎨 *"Color is my day-long obsession, joy and torment."* — Claude Monet
