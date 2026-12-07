# 🌱 WebGL 零基础入门教程（6 课微步渐进版）

> **专为「完全不会 WebGL、但会基础 JS」的同学设计。**
> 规则只有一条：**每一课只引入 1 个新概念**，绝不一次塞 5 个名词！每一课都可以直接在浏览器里动手拖动参数，实时看画面和代码一起变化。

---

## 怎么学这套教程？

1. 打开 [`basics/index.html`](./index.html)（推荐用 VS Code `Live Server` 或本地静态服务打开），按顺序从 **第 1 课** 玩到 **第 6 课**。
2. 每一课里先玩页面上的交互控件，看懂右侧高亮的**“本课唯一新增代码”**，再打开对应的 `.html` 源码，跟着底部的「30 秒小实验」亲手改 1 行代码。
3. 学完这 6 课后，你再回头看外层的 **Predy 渲染引擎进阶实战（[`../index.html`](../index.html)）**，会发现原来那些天书般的 2D 纹理、相机矩阵、二进制索引和 FBO 全都迎刃而解！

---

## 课程地图（每课只学 1 件事）

| 课程 | 交互练习页 | 本课唯一核心概念 | 完成后你会彻底搞懂 |
| :--- | :--- | :--- | :--- |
| **先导课** | [`../00-shader-pipeline.html`](../00-shader-pipeline.html) | `vs` / `fs` 回调流水线 | GPU 怎么自动调用 `void main()` |
| **入门 1** | [`01-hello-point.html`](./01-hello-point.html) | **画 1 个点 + NDC 坐标系** | 不用数组和 Buffer，15 行 WebGL 代码画出 1 个点；坐标为什么是 `-1 ~ +1` |
| **入门 2** | [`02-uniform-and-motion.html`](./02-uniform-and-motion.html) | **`uniform` 全局变量 + 动画** | JS 怎么把颜色、位置、时间传进 Shader，让点动起来 |
| **入门 3** | [`03-buffer-and-triangle.html`](./03-buffer-and-triangle.html) | **Buffer + `attribute` + 三角形** | 一次传多个点、`setAttribute` 怎么切片、`POINTS / LINE_LOOP / TRIANGLES` 的区别 |
| **入门 4** | [`04-varying-gradient.html`](./04-varying-gradient.html) | **`varying` 跨阶段插值** | 给 3 个顶点上色，显卡为什么能自动算出中间几万个像素的渐变 |
| **入门 5** | [`05-transform-2d.html`](./05-transform-2d.html) | **2D 平移 / 缩放 / 旋转** | 为什么不在 JS 里改顶点数组，而在 `vs` 里算位置（自然过渡到矩阵） |
| **入门 6** | [`06-texture-and-uv.html`](./06-texture-and-uv.html) | **贴图 + `UV` 坐标 + 简易滤镜** | 图片怎么贴到矩形上、为什么会上下颠倒 (`1.0 - uv.y`)、1 行代码写变灰/反色滤镜 |

---

## 零基础防劝退 3 条心法

1. **永远把 WebGL 当成两段回调函数**：
   - `vs`（顶点着色器）= 给每个顶点算位置（交作业给 `gl_Position`）。
   - `fs`（片元着色器）= 给每个像素涂颜色（交作业给 `gl_FragColor`）。
2. **不要去背底层初始化 API**：
   - 编译着色器、创建 Buffer 这类固定套路，全部交给 [`../lib/mini-gl.js`](../lib/mini-gl.js) 处理。你只关注**数据怎么传进去**和**着色器里那 3 行代码**。
3. **颜色和坐标都是小数**：
   - 坐标不是 `0 ~ 640px`，而是 `-1.0 ~ +1.0`（中心是 `(0, 0)`，Y 轴向上）。
   - 颜色不是 `0 ~ 255`，而是 `0.0 ~ 1.0`（比如纯红是 `vec4(1.0, 0.0, 0.0, 1.0)`）。
