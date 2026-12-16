---
layout: paper
title: "GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation"
section: wm
page_id: "2612013420"
permalink: /zh/wm/gswam-a-unified-gaussian-world-action-model-for-robotic-manipulation-2612013420/
---

### Abstract

World Action Model(WAM)透過聯合建模未來觀測與機器人動作,為機器人操作提供了頗具前景的學習範式。然而,現有方法大多運作於 2D 影像空間,難以明確捕捉空間場景動態、維持跨視角幾何一致性,並有效對齊視覺觀測與機器人動作。為解決此問題,作者提出 GSWAM,一套以 3D Gaussian Splatting(3DGS)為基礎的 World Action Model,在統一的 3D 空間中聯合建模場景動態與機器人動作。作者首先以 Gaussian 變分自編碼器(GSVAE)將 3DGS 場景壓縮為幾何一致的潛在表示,接著在共享的 3D 錨定空間內對齊場景與動作,使 GSWAM 得以明確建模 3D 場景動態與機器人動作的聯合分佈。基於此表示,作者設計了以 3D 錨點為基礎的空間擴散 transformer,建模場景與動作之間的空間互動;為適應兩種模態不同的生成特性,進一步採用解耦的 flow timestep,使模型能同時學習場景-動作生成與動作條件化的未來場景預測。在模擬與真實世界機器人操作任務上的實驗顯示,GSWAM 在動作生成與未來場景預測兩方面皆優於代表性既有方法。論文於 2026 年 12 月 1 日發布於 arXiv,確認為 CoRL 2026 接受論文,作者團隊來自哈爾濱工業大學(深圳)與清華大學(深圳)。

### Method

- **要解決的問題**:現有 World Action Model(如 WorldVLA、UWM)大多在 2D 影像空間中聯合建模觀測與動作,雖能捕捉豐富的外觀變化,卻無法明確表示操作任務所必需的 3D 幾何關係(如物件位置、跨視角一致性),即便生成的未來影片在視覺上看似合理,仍可能導致跨視角不一致的控制目標。此外,2D WAM 普遍存在「模態對齊落差」:視覺觀測存在於像素空間,機器人動作則定義於關節空間或末端執行器的 3D 姿態空間,兩者的對應關係只能隱式地從資料中學習。既有的 3D 世界模型雖能預測未來 3D 狀態,卻通常無法直接生成機器人動作,限制了聯合建模在 WAM 中的效益;而既有 3D 變分自編碼器主要針對物件層級重建設計,難以直接擴展至多物件的機器人操作場景。

- **Main method**:GSWAM 首先從多視角觀測建構結構化的多視角 Gaussian 網格表示,接著以提出的 GSVAE(Gaussian 變分自編碼器)搭配跨視角對應一致性約束,將 3DGS 場景壓縮為具空間錨點的幾何一致 3D 潛在表示。在此表示基礎上,GSWAM 將機器人動作對齊至同一個 3D 錨定空間,使模型能在共享的 3D 錨定空間中生成未來的 3DGS 潛在表示與機器人動作序列,明確建模 3D 場景變化與機器人動作的聯合分佈。為此,作者設計了以 3D 錨點為基礎的空間擴散 transformer,建模場景 token 與動作 token 之間的空間互動;由於場景與動作兩種模態具有不同的生成特性,GSWAM 進一步採用解耦的 flow matching timestep,讓模型能同時學習場景-動作聯合生成,以及以動作為條件的未來場景預測兩項任務。

- **和以往方式的差異**:與既有 2D WAM(如 WorldVLA、UWM)僅在像素空間隱式學習視覺與動作對應關係不同,GSWAM 將場景與動作同時錨定於顯式的 3D 空間,使末端執行器運動與局部 3D 場景變化的關係能被更直接地捕捉。與同樣採用 3DGS 作為場景表示的既有方法(如 ManiGaussian、DP4)相比,這些方法通常直接在原始無序的 Gaussian 集合上做未來場景預測,難以充分發揮聯合場景-動作建模的優勢;GSWAM 則先以 GSVAE 將 3DGS 壓縮為緊湊的 3D 錨定潛在表示,再於潛在空間中進行場景-動作的 flow matching,避免了直接建模無序 Gaussian 集合的訓練困難,同時支援穩定的生成式建模與直接監督。

- **關鍵方法圖**:見下方嵌入圖片——第一張圖對比既有 2D WAM 與 GSWAM 的核心差異:2D WAM 缺乏建模空間物理動態的能力且存在跨視角幾何不一致問題,而 GSWAM 在 3D 錨定空間中聯合建模場景與動作,實現幾何一致的世界建模與具空間基礎的動作推理;第二張圖展示 GSWAM 整體框架——從多視角觀測建構結構化 Gaussian 網格、以 GSVAE 壓縮為 3D 錨定潛在表示、再以 3D-anchor-based 空間擴散 transformer 搭配解耦 flow timestep 進行場景-動作聯合生成與動作條件化未來場景預測。

![Figure]({{ site.baseurl }}/assets/images/2612.01342_gswam_teaser.png)

_Figure 1: 2D WAM 缺乏建模空間物理動態的能力且存在跨視角幾何不一致問題,而 GSWAM 在 3D 錨定空間中聯合建模場景與動作,實現幾何一致的世界建模與具空間基礎的動作推理_

![Figure]({{ site.baseurl }}/assets/images/2612.01342_gswam_framework.png)

_Figure 2: GSWAM 整體框架——結構化多視角 Gaussian 網格、GSVAE 3D 錨定潛在壓縮,與 3D-anchor-based 空間擴散 transformer 的場景-動作聯合生成_

### Result

- **主要增強部分**:在 LIBERO 模擬 benchmark 上,GSWAM 達成 85.4% 的平均成功率,為所有比較方法中最高;相較 OpenVLA、SpatialVLA 等 VLA 方法,GSWAM 不僅依賴當前視覺觀測生成動作,還透過未來場景預測學習動作與環境變化的關係,在需要較強空間推理、目標狀態理解與長 horizon 決策的 Spatial、Goal、Long 子套件上展現明顯優勢。在 RLBench benchmark 上,GSWAM 於單視角與多視角設定下分別達成 65.7% 與 74.3% 的平均成功率,均優於對應設定下的其他方法;相較同樣採用 3DGS 的 ManiGaussian 與 DP4,GSWAM 分別以平均成功率高出 20.9 與 14.1 個百分點勝出,驗證了先壓縮至潛在空間再進行聯合生成的設計優勢。在真實世界評測中,GSWAM 於五項機器人操作任務上達成 61.6% 的平均成功率,顯著優於 Diffusion Policy(高 24.4 個百分點)與 UWM(高 10.8 個百分點),在需要建模接觸關係、局部空間變化與精確放置的 Cup to Plate 與 Push Blocks 任務上表現尤為突出。

- **結果是否公正**:論文在 LIBERO 模擬、RLBench(單/多視角雙設定)與真實世界五項任務三種環境下進行評測,並與涵蓋 VLA 方法(OpenVLA、SpatialVLA)、2D WAM 方法(WorldVLA、UWM)、顯式 3D 操作方法(PerAct、GNFactor)以及同樣採用 3DGS 的既有方法(ManiGaussian、DP4)等多元基線比較,涵蓋範圍廣泛;另有獨立的 World Model Evaluation 與消融實驗章節拆解設計選擇的個別貢獻,整體實驗設計具一定說服力。

### Limitation

- **已知 limitation**:論文明確列出三項限制。其一,與其他 3D 方法類似,GSWAM 在使用多視角 RGB-D 輸入時需要相機標定(camera calibration),對部署環境的硬體設置提出額外要求。其二,生成的 3DGS 場景品質受限於前饋式重建模型的表現;在精細操作場景中,仍需額外的深度資訊與相機外參對齊以提升幾何精確度。其三,GSWAM 可能受大規模動態場景變化影響,作者指出未來工作將把 GSWAM 延伸至動態場景以處理更複雜的環境互動。

- **從 result 來看的弱項**:論文雖在三種環境下證明 GSWAM 優於既有方法,但真實世界評測僅涵蓋五項任務,相較模擬環境的任務多樣性仍屬有限;此外,3DGS 表示本身對靜態場景假設的依賴,意味著論文呈現的真實世界成功率可能無法完全反映高度動態或快速變化場景下的穩健性,這與作者自陳的限制相呼應。

### Related work

- GSWAM 與本頁「Robot-Specific Action-Conditioned World Models」主題下既有以 3DGS 為場景表示的論文(ManiGaussian、DP4)處理相同的技術路線,但差異在於「如何處理 3DGS 表示本身」——既有方法傾向直接在原始無序 Gaussian 集合上做預測,GSWAM 則透過 GSVAE 先壓縮為結構化潛在表示再進行生成式建模,此設計選擇是論文相對既有 3DGS-based WAM 的核心技術貢獻。
- 與 2D WAM 方法(WorldVLA、UWM,本頁已有相關收錄)相比,GSWAM 代表了 WAM 研究從 2D 像素空間走向顯式 3D 空間建模的技術路線延伸,呼應本頁第 2 類「Robot-Specific Action-Conditioned World Models」中關於跨視角一致性與動作-觀測對齊的持續演進主題。
- 判斷值得 survey 的程度:中高。GSWAM 已確認獲 CoRL 2026 接受,針對 2D WAM 的跨視角幾何不一致與模態對齊落差這兩項長期存在的問題提出具體的 3D 表示解法,並在三種評測環境下皆取得當前最佳表現,方法論具代表性意義。

### Conclusion

- **綜合評價**:GSWAM 針對既有 World Action Model 侷限於 2D 影像空間、難以明確捕捉空間幾何與動作對齊的問題,提出以 3D Gaussian Splatting 為基礎、透過 GSVAE 壓縮為幾何一致潛在表示並以 3D 錨定空間聯合建模場景與動作的統一框架,在模擬與真實世界操作任務上均取得優於既有 2D 與 3D WAM 方法的表現,驗證了顯式 3D 場景表示對 World Action Model 的實質助益。
- **與其他重要文章的關係**:GSWAM 可視為本頁「Robot-Specific Action-Conditioned World Models」主題中 3D 表示路線的代表性延伸作品,與 2D WAM 陣營(如 τ0-WM、DreamZero)在表示空間選擇上形成鮮明對比,也與同樣探索 3D 表示的既有工作(ManiGaussian、DP4)在「如何壓縮 3D 表示以利生成式建模」上提出不同解法。ROCm/AMD 在此領域值得關注之處:GSWAM 的訓練管線涉及 3D Gaussian Splatting 的可微分光柵化渲染、GSVAE 變分編碼與空間擴散 transformer 的聯合訓練,這類結合圖形學渲染管線與深度生成模型的混合工作負載,對底層加速器在可微分渲染運算元、3D 資料結構記憶體佈局最佳化,以及擴散模型訓練效能上的支援成熟度提出要求;隨著 3D 場景表示逐漸成為 World Action Model 研究的重要分支,及早驗證此類可微分 3DGS 渲染與擴散生成混合管線在 ROCm 軟體棧上的相容性與效能,是值得關注的生態系拓展方向。
