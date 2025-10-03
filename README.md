# Nexcent - Community Management Platform

一個基於 Figma 設計完全實作的現代化社群管理平台網站，提供完整的響應式體驗和流暢的使用者介面。

![Nexcent Preview](images/hero-illustration.svg)

## 🌟 專案特色

- ✨ **完美還原 Figma 設計** - 100% 按照設計稿實作
- 📱 **完全響應式設計** - 支援所有裝置尺寸
- 🎨 **現代化 UI/UX** - 流暢動畫與互動效果
- ⚡ **高效能載入** - 優化的資源載入
- 🖼️ **真實設計素材** - 直接從 Figma 提取的圖片資源
- 🎯 **SEO 友善** - 語意化 HTML 結構

## 🚀 功能亮點

### 主要區塊
- **Hero Section** - 吸引人的首頁橫幅
- **Clients Showcase** - 合作夥伴展示
- **Community Features** - 社群功能介紹
- **Achievements** - 數據成就展示
- **Testimonials** - 客戶推薦
- **Blog Section** - 最新文章
- **Footer** - 完整的頁腳資訊

### 互動功能
- 🖱️ 滑順滾動效果
- 📊 數字動畫計數器
- 🎭 元素淡入動畫
- 📱 響應式導航選單
- 📝 表單處理功能

## 🛠️ 技術棧

- **HTML5** - 語意化標記
- **CSS3** - 現代化樣式與動畫
- **Vanilla JavaScript** - 純原生 JS 互動
- **Google Fonts** - Inter 字體家族
- **SVG Graphics** - 向量圖形支援
- **Figma API** - 設計資源整合

## 📁 專案結構

```
demo/
├── index.html          # 主頁面檔案
├── styles.css          # 樣式表
├── script.js           # JavaScript 功能
├── README.md           # 專案說明文件
└── images/             # 圖片資源目錄
    ├── hero-illustration.svg
    ├── unlock-illustration.svg
    ├── calendar-illustration.svg
    ├── testimonial-image.png
    ├── blog-image-1.png
    ├── blog-image-2.png
    ├── blog-image-3.png
    ├── client-logo-1.svg
    ├── client-logo-2.svg
    ├── client-logo-3.svg
    ├── client-logo-4.svg
    ├── client-logo-5.svg
    ├── client-logo-6.svg
    ├── client-logo-7.svg
    ├── icon-community.svg
    ├── icon-membership.svg
    └── icon-national.svg
```

## 🎨 設計系統

### 色彩配置
- **主要色彩**: `#4CAF4F` (綠色)
- **次要色彩**: `#263238` (深灰)
- **中性色彩**: `#717171`, `#89939E`, `#ABBED1`
- **背景色彩**: `#F5F7FA`, `#FFFFFF`

### 字體系統
- **字體家族**: Inter (Google Fonts)
- **字重**: 400 (Regular), 500 (Medium), 600 (SemiBold), 700 (Bold)

### 響應式斷點
- **大螢幕**: 1200px+
- **平板**: 768px - 1199px
- **手機**: < 768px

## 🚀 快速開始

### 1. 下載專案
```bash
# 下載或複製專案檔案到本地目錄
```

### 2. 開啟專案
```bash
# 使用任何網頁伺服器開啟 index.html
# 或直接在瀏覽器中開啟檔案
```

### 3. 本地開發伺服器 (可選)
```bash
# 使用 Python
python -m http.server 8000

# 使用 Node.js
npx serve .

# 使用 PHP
php -S localhost:8000
```

然後在瀏覽器中開啟 `http://localhost:8000`

## 📱 響應式設計

網站在以下裝置上完美顯示：
- 🖥️ 桌面電腦 (1200px+)
- 💻 筆記型電腦 (992px - 1199px)
- 📱 平板電腦 (768px - 991px)
- 📱 手機 (< 768px)

## ⚡ 效能優化

- **圖片優化** - SVG 向量圖形與優化的 PNG
- **CSS 優化** - 精簡的樣式表
- **JavaScript 優化** - 純原生 JS，無外部依賴
- **載入優化** - 延遲載入動畫效果

## 🎯 瀏覽器支援

- ✅ Chrome (最新版本)
- ✅ Firefox (最新版本)
- ✅ Safari (最新版本)
- ✅ Edge (最新版本)
- ✅ Internet Explorer 11+

## 📝 使用說明

### 導航功能
- 點擊導航選單項目可平滑滾動到對應區塊
- 響應式選單在小螢幕上自動調整

### 互動元素
- **Register 按鈕** - 引導使用者註冊
- **Learn More 按鈕** - 深入了解功能
- **數字計數器** - 滾動到成就區塊時自動播放動畫

### 表單功能
- 聯絡表單支援基本驗證
- 電子郵件訂閱功能

## 🔧 自訂設定

### 修改顏色主題
在 `styles.css` 中找到 `:root` 區塊並修改 CSS 變數：

```css
:root {
    --primary-color: #4CAF4F;
    --secondary-color: #263238;
    /* 其他顏色變數... */
}
```

### 修改內容
直接編輯 `index.html` 中的文字內容即可。

### 新增動畫
在 `script.js` 中可以新增更多 Intersection Observer 動畫效果。

## 📄 授權資訊

此專案僅供學習和展示用途。設計版權歸原 Figma 設計師所有。

## 🤝 貢獻

歡迎提出 Issue 和 Pull Request 來改善這個專案！

## 📞 聯絡資訊

如有任何問題或建議，歡迎聯絡：
- 📧 Email: [your-email@example.com]
- 🌐 Website: [your-website.com]

---

⭐ 如果這個專案對您有幫助，請給個星星支持！

**最後更新**: 2025年10月3日