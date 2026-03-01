---
marp: true
theme: box01
style: |
  :root {
    --main-color: #7c2b10;    /* 主色 */
    --accent-color: #ffffff;  /* 背景/辅色 */
    --text-color: #2d2d2d;
    --header-size: 36px;
    --p-size: 38px;
    --h1-size: 42px;
    --h2-size: 36px;
    --h3-size: 32px;
    --radius: 6mm;
  }
paginate: True
size: 3:4
---

<!-- _class: face -->
# Marp 主题开发 测试文档<!-- fit -->

## 章节标题<!-- fit -->

<div class="hbox">
<center>IAIR@张三 </center>
<center>2025年5月27日</center>
</div>

---

# 一级标题
## 二级标题
### 三级标题

---

## 无序列表
+ 列表项1
+ 列表项2
+ 列表项3
+ 列表项4
+ 列表项5
+ 列表项6
+ 列表项7
+ 列表项8

---

## 行内代码和代码块

本页测试`行内代码`和代码块的样式效果：

```css
/* 无序列表 */
ul{
    margin: 0.5em 0px;
    background-color: #baf3e59c;
    padding: 1em 2em;
    border-radius: 5mm;
}
```
---

## 引用

> 这里是引用

---

## 表格

| 姓名 | 性别 | 年龄 |
| --- | --- | --- |
| 张三 | 女 | 12 |
| 李四 | 男 | 25 |


---

## 样式测试说明
1.	页眉和页脚使用 --main-color 与 --accent-color，简洁美观
2.	标题使用主色突出层级
3.	列表、代码块、引用背景统一为辅色，边框用主色点缀
4.	表格表头用主色背景 + 辅色字体
5.	全局圆角统一 --radius，保持视觉协调
6.	图片和 hbox 元素可居中显示

