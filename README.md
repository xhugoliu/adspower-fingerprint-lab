<a id="zh"></a>

# AdsPower 指纹检测实验

<p align="center"><a href="#en">English</a></p>

用可控的本机页面测试 AdsPower。目标是找出在指定配置下仍可读取的指纹信号，以及浏览器在不同 API、执行环境和读取方式之间暴露的不一致。

[首轮实验记录 · 2026-11-20](experiments/2026-11-20.md)

[复测记录 · 2026-11-21](experiments/2026-11-21.md)

[指纹配置组合复测 · 2026-11-21](experiments/2026-11-21-limits.md)

[多 Profile 对照 · 2026-11-21](experiments/2026-11-21-multiprofile.md)

[WebGL 多图案与透明度复测 · 2026-11-21](experiments/2026-11-21-webgl-alpha.md)

## 阶段发现

下表按实测影响面从大到小排列，参考触发设置、受影响的读取路径和复现范围。

| 项目 | 当前观测 |
| --- | --- |
| WebGL | SunBrowser 157 开启图像噪声后，所测着色器和纹理图案的 `readPixels()` 数组回读值有一个像素与 Real 基线不同。`alpha:false` 的图案中，PNG 解码像素与基线一致。半透明对照中，窗口侧 `toDataURL()` 解码后每次有 14 个像素与基线不同，Worker `convertToBlob()` 解码后仍与基线一致。 |
| 分辨率 | 在 DPR 为 2 的 Mac 桌面配置中，自定义 `1440 × 900` 或 `1920 × 1080` 时，`screen` 返回一半宽高，`matchMedia()` 和实际生效的 CSS `@media` 返回配置尺寸。实测的 Android 预设中，几种宽高读数均一致。 |
| 字体 | 自定义列表移除 PingFang SC 后，普通布局和 Canvas 文本度量回退，已知 PostScript 名称 `local('PingFangSC-Regular')` 仍可加载并渲染。 |
| 定位 | 选择「阻止」后，定位请求被拒绝，Permissions API 仍报 `prompt`。 |

各项发现适用于实验记录所列的设备、内核、配置和输入。样本单位为页面、执行上下文或回读次数，见各组记录。跨设备的区分能力与线上站点的实际采用比例需独立测量。

## 复测工具

[本机采集与对比脚本](tools/probe/README.md) 可用于重复测试。脚本根据首轮实验记录重建。

## 追加实验

在 `experiments/` 下按日期新增记录。同一天有多轮时，可以在文件名中加序号。每轮用下面几项说明结果。

- **假设** — 网页通过什么方式可以观察到差异。
- **环境** — AdsPower 和内核版本、操作系统、对照浏览器、测试配置。
- **步骤** — 基线、单次改动、采样次数、读取 API 与执行环境。
- **结果** — 记录实际读数、可重复次数、异常和反例。
- **范围** — 注明待复测条件，记录配置是否已恢复。

## 许可证

[MIT](./LICENSE)

---

<a id="en"></a>

# AdsPower Fingerprint Lab

<p align="center"><a href="#zh">简体中文</a></p>

Testing AdsPower with controlled local probe pages to identify fingerprint signals that remain readable under specific configurations, as well as inconsistencies exposed across browser APIs, execution contexts, and readback paths.

[Initial Experiment · 2026-11-20](experiments/2026-11-20.md)

[Retest Log · 2026-11-21](experiments/2026-11-21.md)

[Fingerprint Config Combinations Retest · 2026-11-21](experiments/2026-11-21-limits.md)

[Multi-Profile Comparison · 2026-11-21](experiments/2026-11-21-multiprofile.md)

[WebGL Patterns & Alpha Retest · 2026-11-21](experiments/2026-11-21-webgl-alpha.md)

## Interim Findings

Ordered roughly from widest to narrowest observed impact, considering trigger settings, affected readback paths, and reproduction scope.

| Area | Current Observation |
| --- | --- |
| WebGL | With image noise enabled on SunBrowser 157, `readPixels()` array readback differs from the Real baseline by 1 pixel across the tested shader and texture patterns. For `alpha:false` patterns, decoded PNG pixels match the baseline. In the semi-transparent control, window-side `toDataURL()` differs from the baseline by 14 pixels on every run after decoding, while Worker `convertToBlob()` still matches the baseline after decoding. |
| Resolution | On a DPR 2 Mac desktop profile with custom `1440 × 900` or `1920 × 1080`, `screen` reports half the width and height, whereas `matchMedia()` and active CSS `@media` queries reflect the configured dimensions. On the tested Android presets, all dimension readings agree. |
| Fonts | After removing PingFang SC from the custom font list, normal layout and Canvas text metrics fall back, yet the known PostScript name `local('PingFangSC-Regular')` still loads and renders. |
| Geolocation | When set to "Block", geolocation requests are denied, but the Permissions API still reports `prompt`. |

Each finding applies to the devices, browser kernels, configurations, and inputs recorded in the experiment logs. Sample units (pages, execution contexts, or readback runs) are noted in each log. Cross-device distinguishability and real-world adoption on live sites require separate measurement.

## Retest Tools

[Local probe and comparison scripts](tools/probe/README.md) are provided to reproduce the tests, reconstructed from the initial experiment logs.

## Adding Experiments

Add date-stamped notes under `experiments/` (append a sequence number for multiple rounds on the same day). Document each round with:

- **Hypothesis** — How a web page can observe a discrepancy.
- **Environment** — AdsPower and browser kernel versions, OS, control browser, and test profile settings.
- **Procedure** — Baseline, single-variable change, sample count, readback APIs, and execution contexts.
- **Results** — Observed readings, repeatability, anomalies, and counterexamples.
- **Scope** — Pending conditions to retest and whether settings were restored.

## License

[MIT](./LICENSE)
