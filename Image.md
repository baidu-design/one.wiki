# 插入图片

## 基础语法

```html
<img class="配置" src="路径" title="标题" alt="说明">
```

`class` 配置：

- `preview` 表明是带容器的预览图（必须）
- `hero` 表明宽度是通栏（默认布局右对齐）

## 布局语法

### 和文字并列的图片

```
Lorem ipsum dolor sit amet,   ┌───────┐
consectetur.                  │       │
                              │  img  │
                              │       │
                              └───────┘
```

需先写图片：

```html
<img class="preview" src="路径" title="标题" alt="说明">

Lorem ipsum dolor sit amet, consectetur.
```

### 纵向多图

```
Lorem ipsum dolor sit amet,   ┌───────┐
consectetur.                  │       │
                              │  img  │
                              │       │
                              └───────┘
                              ┌───────┐
                              │       │
                              │  img  │
                              │       │
                              └───────┘
```

需要写成（注意空行）：

```html
<img class="preview" src="路径" title="标题" alt="说明">

<img class="preview" src="路径" title="标题" alt="说明">

Lorem ipsum dolor sit amet, consectetur.
```

### 横向对比图

```
Lorem ipsum dolor sit ┌───────┐ ┌───────┐
amet, consectetur.    │       │ │       │
                      │  img  │ │  img  │
                      │       │ │       │
                      └───────┘ └───────┘
                       good      bad
```

需要写成（）：

```html
<img class="preview good" src="路径" title="标题" alt="说明">

<img class="preview bad" src="路径" title="标题" alt="说明">

Lorem ipsum dolor sit amet, consectetur.
```


### 连续图文并列

```
Lorem ipsum dolor sit amet,   ┌───────┐
consectetur.                  │       │
                              │  img  │
                              │       │
                              └───────┘
Lorem ipsum dolor sit amet,   ┌───────┐
consectetur adipisicing elit. │       │
                              │  img  │
                              │       │
                              └───────┘
```

需要写成（注意 `***`）：

```html
<img class="preview" src="路径" title="标题" alt="说明">

Lorem ipsum dolor sit amet, consectetur.

***

<img class="preview" src="路径" title="标题" alt="说明">

Lorem ipsum dolor sit amet, consectetur adipisicing elit.
```