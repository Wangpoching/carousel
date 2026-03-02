# 🎠 Vanilla Carousel

不依賴任何 JS 套件，純手刻的無限輪播元件。

---

## 📦 檔案結構

```
├── index.html
├── style.css
├── normalize.css
└── README.md
```

---

## 🚀 使用方式

### 1. 新增圖片

在 `index.html` 的 `.carousel-inner` 裡新增 `.carousel-item`：

```html
<div class="carousel-item">
  <img src="你的圖片網址" class="d-block w-100" alt="圖片描述">
  <div class="carousel-caption d-none d-md-block">
    <h5>標題</h5>
    <p>說明文字</p>
  </div>
</div>
```

### 2. 同步更新 Indicator

每新增一張圖片，就在 `.carousel-indicators` 對應新增一個 `<li>`：

```html
<li data-target="#carouselExampleCaptions" data-slide-to="3"></li>
```

> `data-slide-to` 的數字從 0 開始，依序遞增。

---

## ⚙️ 運作原理

### 無限循環

在初始化時，會自動將第一張和最後一張複製並分別貼到尾端與首端：

```
實際結構：[最後一張的複製] [第1張] [第2張] ... [最後一張] [第一張的複製]
```

當滑到複製的那張時，會瞬間（不帶動畫）跳回真實的對應位置，使用者不會察覺。

### 防快速點擊

透過 `isAnimating` flag，在動畫進行中忽略所有點擊，避免連點造成位置錯亂。

---

## 🎨 客製化

### 更換圖片來源

目前使用 [Picsum Photos](https://picsum.photos) 作為測試圖片，格式為：

```
https://picsum.photos/id/[圖片ID]/[寬]/[高]
```

可至 [https://picsum.photos/images](https://picsum.photos/images) 瀏覽所有可用的圖片 ID。

### 調整遮罩深度

在 `style.css` 找到 `.carousel-item::after`，調整 `rgba` 的第四個參數（0 ~ 1）：

```css
.carousel-item::after {
  background: rgba(0, 0, 0, 0.3); /* 數字越大越暗 */
}
```

### 調整動畫速度

在 `style.css` 找到 `.carousel-inner` 的 `transition`：

```css
.carousel-inner {
  transition: left 0.5s linear; /* 0.5s 可自由調整 */
}
```

---

## 🛠️ 技術細節

| 項目 | 說明 |
|---|---|
| 排版 | Flexbox + `flex-shrink: 0` |
| 滑動 | 動態改變 `left` 值 |
| 動畫 | CSS `transition` |
| 無限循環 | Clone 頭尾 + `transitionend` 偷跳 |
| 防快速點擊 | `isAnimating` flag |

---

## 📋 瀏覽器支援

所有支援 ES6 的現代瀏覽器（Chrome、Firefox、Safari、Edge）。