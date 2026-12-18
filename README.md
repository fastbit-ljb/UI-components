# UI-components

纯原生 **HTML / CSS / JavaScript** 交互微组件实验仓，聚焦动效细节、CSS 底层特性对比与无障碍交互状态管理（零框架依赖）。

- **在线双方案对比体验（GitHub Pages）**：[https://fastbit-ljb.github.io/UI-components/](https://fastbit-ljb.github.io/UI-components/)
- **单页直达**：[Single Slider 版](https://fastbit-ljb.github.io/UI-components/theme-toggle/single/) · [Overlay 遮罩版](https://fastbit-ljb.github.io/UI-components/theme-toggle/overlay/)

---

## Day/Night Theme Toggle · 两套实现对照

目录 `theme-toggle/` 下保留了同一日夜切换微交互开关的两种实现，用于直接对比 DOM 复杂度、动效质感与边界状态处理：

| 维度 | `theme-toggle/single/`（改进版） | `theme-toggle/overlay/`（初版） |
|---|---|---|
| **日月形变机制** | 单滑块节点 + CSS `@property` 7 色标渐变插值 + `::before` 伪元素陨石坑旋转（`0deg → -40deg`） | 嵌套 `.theme-toggle__moon-mask` + 3 个 `.theme-toggle__crater` 子节点平移遮罩 |
| **连点与卡死防护** | 校验 `is-animating` 锁拦截连点 + `1600ms` 兜底 `setTimeout`，避免切后台漏触发 `transitionend` 导致按钮锁死 | 无连点锁，仅依赖 `background-color` 的 `transitionend` 清理状态 |
| **动效与尺寸** | 渐变天空底色、`0.8s` 过渡 + `1.4s` 形变曲线，`--base-scale: 26px` 实用比例 | 纯色天空底色、`0.3s` 快速滑入，`--base-scale: 120px` 放大展示比例 |
| **无障碍与存储** | 均实现 `role="switch"`、动态 `aria-checked` / `aria-label` 与 `localStorage` 异常容错 | 同左 |

---

## 目录结构

```text
UI-components/
├── index.html                   # 双方案并排在线预览与实现对比页
└── theme-toggle/
    ├── README.md                # 组件版本说明
    ├── single/                  # CSS @property 单节点渐变 + 旋转陨石坑 + 防连点锁
    │   ├── index.html
    │   ├── style.css
    │   └── script.js
    └── overlay/                 # 嵌套月亮遮罩滑入初版实现
        ├── index.html
        ├── style.css
        └── script.js
```

## 本地运行

纯静态文件，直接用浏览器打开根目录 `index.html`（或任意子目录的 `index.html`）即可预览；也可启动本地静态服务：

```bash
python -m http.server 8000
# 访问 http://127.0.0.1:8000/
```
