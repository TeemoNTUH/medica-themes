# Medica — 醫療場域 Bootstrap 主題

基於 [Bootswatch](https://github.com/thomaspark/bootswatch) (Bootstrap 5.3.8) 打造的醫療風格主題，由 Medica Studio 維護。

---

## 設計理念

| 面向 | 說明 |
|------|------|
| **色彩** | 以沉穩「醫療藍 `#0077B6`」為主色，搭配「健康綠 `#00B894`」、「警示紅 `#D63031`」、「注意黃 `#F0A500`」作語意色，符合醫療 Triage 慣例 |
| **字體** | 預設 **Noto Sans TC** + **Inter**，同時支援中文與西文，資訊密度高的臨床介面也清晰可讀 |
| **無障礙** | 對比度比值設為 3:1 (`$min-contrast-ratio: 3`)，高於多數 Bootswatch 主題 |
| **元件強化** | Alert 帶左邊框色帶、Table 表頭大寫加粗、Card 微陰影、Badge 間距加寬，適合儀表板與病歷列表 |

---

## 快速使用

### 方式一：直接替換 CSS

把 `dist/medica/bootstrap.min.css` 複製到你的專案，取代原本的 Bootstrap CSS：

```html
<link rel="stylesheet" href="path/to/medica/bootstrap.min.css">
```

> 仍需引入 Bootstrap JavaScript 才能使用 modal、dropdown 等互動元件。

### 方式二：npm + Sass 匯入（推薦）

```bash
# 在你的專案中安裝 bootstrap
npm install bootstrap
```

然後在你的 SCSS 入口檔：

```scss
// 1. 先匯入醫療主題變數（可在這之前覆寫你自己的變數）
@import "path/to/medica/variables";

// 2. 匯入整包 Bootstrap
@import "~bootstrap/scss/bootstrap";

// 3. 匯入醫療主題結構樣式
@import "path/to/medica/bootswatch";
```

### 方式三：React / Vite 等打包工具

```js
// 在 index.js 或 App.js 最上面
import "path/to/medica/bootstrap.min.css";
```

---

## 自行編譯 / 修改主題

需要 Node.js 環境。

```bash
# 1. 安裝依賴
npm install

# 2. 只編譯 medica 主題
npx grunt build:medica

# 3. 或編譯所有主題
npm run build
```

產出檔案位於 `dist/medica/`：

| 檔案 | 說明 |
|------|------|
| `bootstrap.css` | 完整 CSS（未壓縮） |
| `bootstrap.min.css` | 壓縮版 CSS（正式環境使用） |
| `bootstrap.rtl.css` | RTL 版本 |
| `_variables.scss` | 設計 Token（色彩、字體、間距等） |
| `_bootswatch.scss` | 結構覆寫樣式 |

### 客製化要點

- **改色彩**：編輯 `_variables.scss` 的 `$primary`、`$success`、`$danger` 等
- **改字體**：編輯 `$font-family-sans-serif` 和 `$web-font-path`
- **改元件**：在 `_bootswatch.scss` 新增或覆寫規則

---

## 語意配色對照

| Bootstrap class | 色碼 | 醫療用途 |
|-----------------|------|----------|
| `primary` | `#0077B6` | 主操作、導覽、品牌識別 |
| `success` | `#00B894` | 正常指標、確認、生命徵象 OK |
| `info` | `#0097A7` | 資訊提示、輔助說明 |
| `warning` | `#F0A500` | 注意、需追蹤 |
| `danger` | `#D63031` | 危急、異常值、錯誤 |
| `secondary` | `#6B7D8D` | 次要操作、停用狀態 |

---

## 授權

MIT License（同 Bootswatch）
