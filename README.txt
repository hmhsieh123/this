佛・書畫線上展覽：純 HTML + CSS / Android 5.0.1 相容版

主要調整：
1. 完全移除 JavaScript。
2. 使用 radio + label 控制左右切換與圓點。
3. 使用 checkbox + label 控制點圖放大與關閉。
4. 移除 aspect-ratio、inset、CSS Grid、CSS 變數等新式語法。
5. 圖片使用 width:100%; height:auto;，依 SVG 原始比例自動縮放。
6. 加入 -webkit-transform 與 -webkit-animation，提升舊版 Android WebView 相容性。
7. 手機與橫向螢幕有獨立 media query。

限制：
- 因完全不使用 JavaScript，本版不提供自動輪播、鍵盤方向鍵或手指滑動判斷。
- 左右箭頭、圓點切換與點圖放大可正常使用。
