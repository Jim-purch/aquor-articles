---
title: 用 CSS linear() 写一条临界阻尼弹簧
date: 2026-12-23
summary: 按钮按下要在 100ms 内响应，抬起要像弹簧一样回位。CSS transition 做不到「先快后慢到几乎停住」，直到 linear() 可以。
tags: [CSS, 动效, 交互设计]
---

做界面动效时我一直用贝塞尔曲线，直到发现有些曲线「不像物体运动」。

## 缓动曲线的问题

`ease-out` 之类的人造曲线，终点处速度是「突然归零」的——元素冲到位置后立刻停住，没有「快到位时减速、最后一点点慢慢贴合」的感觉。真实物体不是这样运动的。

而弹簧是：给一个目标值，物体带着速度接近它，越靠近越慢，临界阻尼时恰好不过冲。

## linear() 是什么

`linear()` 是 CSS 的缓动函数，可以把任意曲线按等间隔采样成一串点：

```css
:root {
  --aq-spring: linear(
    0, 0.0437, 0.1418, 0.2602, 0.3797, 0.4905, 0.588, 0.6709, 0.7397, 0.7958,
    0.841, 0.8769, 0.9051, 0.9272, 0.9444, 0.9577, 0.9679, 0.9757, 0.9816,
    0.9862, 0.9896, 0.9922, 0.9942, 0.9956, 0.9967, 0.9976, 0.9982, 0.9987,
    0.999
  );
}
```

这 29 个点就是一条临界阻尼弹簧（阻尼比 1.0，响应时间约 0.38 秒）的位移曲线。

## 怎么算出来的

临界阻尼弹簧的解析解是：

```
x(t) = 1 - (1 + ωt) · e^(-ωt)        其中 ω = 2π / response
```

在 `[0, T]` 上取 29 个等间隔点（T 取到振幅衰减到 0.1% 的时刻，约 0.56 秒），把每个点的 `x(t)` 写进 `linear()` 即可。

用 `@supports` 做渐进增强——不支持 `linear()` 的浏览器回落到一条接近的贝塞尔：

```css
:root {
  --aq-spring: cubic-bezier(0.32, 0.72, 0, 1);
}

@supports (transition-timing-function: linear(0, 1)) {
  :root { --aq-spring: linear(/* ... */); }
}
```

```visual
{"type":"video","src":"/visuals/2026-12-23-css-linear-spring-easing/spring.mp4","poster":"/images/2026-12-23-css-linear-spring-easing/spring-poster.png","title":"ease-out 与临界阻尼弹簧的位移曲线对比","caption":"两条曲线同样在 380ms 内到位：ease-out 冲到位就停，临界阻尼弹簧起步慢、临近目标逐渐贴地（动画 6 秒循环）。","aspect":"16/9"}
```

## 按下和抬起用两套时长

一个容易忽略的细节：**按下要快，抬起才用弹簧**。

```css
.aq-pressable {
  transition: transform var(--aq-duration-release) var(--aq-spring);
}

.aq-pressable:active {
  transform: scale(0.97);
  transition-duration: 100ms;
  transition-timing-function: var(--aq-ease-out);
}
```

按下是「立刻有反馈」，用 100ms 的短促缓出；抬起是「回到原位」，用弹簧。两者时长差 4 倍，触感上就是「点下去马上响应，松开后轻轻弹回」。

## 什么时候才该有回弹

阻尼比小于 1 才有回弹（冲过头再回来）。我一直的判断是：**回弹只留给带动量的手势**——甩动、拖拽释放、抛掷。菜单淡入、按钮抬起这类没有动量来源的交互，加回弹会显得轻浮。

所以这个站点上所有交互都用临界阻尼。哪天加了抽屉或轮播，再给它们单独配 0.8 阻尼的曲线。

## 只动合成器友好的属性

`transform` 和 `opacity` 不触发布局与重绘，可以全程跑在合成线程上。阴影和 `backdrop-filter` 的过渡会掉帧，别把它们放进 transition 列表。

## 无障碍

```css
@media (prefers-reduced-motion: reduce) {
  .aq-pressable,
  .aq-pressable:active {
    transform: none !important;
    transition-duration: 120ms;
    transition-timing-function: linear;
  }
}
```

减弱动效不是「没有反馈」，而是把位移和弹性换成颜色、透明度这类不引发前庭反应的反馈。
