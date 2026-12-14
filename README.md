# 色鍵去背 Chroma Key Matte

單一自包含 `index.html`，零外部相依。在程序化生成的綠幕畫面（膚色人物、逐根髮絲、揮手動態模糊、綠幕漸層與雜訊）上實作色彩差異鍵控。

## 功能

- Color-difference keying：`α = 1 − [(G − max(R,B))/G]/0.75 × gain（亮度不變）`，黑切／白切重映射
- 溢色抑制（spill suppression）：把前景多餘綠色壓回 `max(R,B)` 附近，消除綠邊
- 邊緣修整：choke 收縮 alpha 曲線、feather 以 3×3 box blur 羽化
- 合成／遮罩／去背前景三種顯示模式，三種程序化背景（日落、城市、棋盤格）
- 動畫（人物浮動、髮絲擺動、手臂揮動）、一鍵最佳化預設、覆蓋率／邊緣像素／溢色修正統計
- `window.__app` 暴露 `keyAlpha`、`despillPixel`、`refineMatte`、`compositeOver`、`generateScene`、`processFrame` 供無頭測試

## 免責聲明

非營利教育用途，教學示意，合成示範影像。所有畫面皆由程式即時生成，未使用任何真實人物影像。
