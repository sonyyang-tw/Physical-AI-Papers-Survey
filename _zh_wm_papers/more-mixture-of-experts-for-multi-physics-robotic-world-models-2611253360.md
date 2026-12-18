---
layout: paper
title: "MoRE: Mixture-of-Experts for Multi-Physics Robotic World Models"
section: wm
page_id: "2611253360"
permalink: /zh/wm/more-mixture-of-experts-for-multi-physics-robotic-world-models-2611253360/
---

### Abstract

-

機器人世界模型應能預測物體在機器人動作與物理動態下如何演變。近期的 3D world model 已展現強大預測能力,但在處理「多樣物體互動產生的異質動態」上仍然吃力——現有學習式動態模型大多針對單一材質類型、工具或任務設計,難以泛化至異質操作場景;更近期的生成式 world model 雖有更強的可擴展性與場景覆蓋度,但主要為視覺預測最佳化,缺乏真實機器人執行所需的精確 3D 結構與動作接地。本文提出 MoRE,一個以「剛體(rigid)、可變形(deformable)、可抓握(prehensile)」三種物理狀態為組織原則的混合運動專家(Mixture of Motion Experts)3D world model,使單一模型能同時捕捉多樣物理行為、同時保留各狀態特有的歸納偏誤(inductive bias)。MoRE 在混合模擬與真實資料上訓練,並可與 Model Predictive Control (MPC) 整合以支援多樣操作任務。實驗顯示 MoRE 在跨物理狀態的預測準確度上均有提升,進而帶來更強的真實世界 MPC 表現。本文由伊利諾大學香檳分校(UIUC)團隊完成,已獲 **CoRL 2026** 接受(2026 年 11 月 19 日提交 arXiv,論文資訊欄位確認收錄)。

![Figure]({{ site.baseurl }}/assets/images/2611.25336_teaser.png)
*Figure 1：MoRE 透過將工具-物體互動路由至專門的運動專家，預測動作條件式 3D 動態。此統一 MoE 模型同時處理剛體與可變形物體、以及可抓握與非抓握接觸，訓練於混合模擬與真實資料，支援 20 FPS 即時預測並能跨任務、材質、物體泛化。*

### Method

-

要解決的問題：建構通用機器人動態模型極具挑戰,因為真實世界操作涉及異質物理行為、複雜接觸與多樣互動機制。理想的機器人 world model 必須同時具備精確性、物理合理性、3D 感知能力,並以機器人-物體互動為根基,且要能跨越從剛體到可變形材質、從抓握式到非抓握式互動的多種物理狀態泛化。既有方法只解決了問題的一部分:基於物理的模擬方法(如 PhysTwin、PhysGaussian)可支援長 horizon rollout,但需要繁重的系統辨識與昂貴最佳化;學習式動態模型(如 AdaptiGraph、ParticleFormer)省去顯式系統辨識,但多數針對單一材質類型、工具或任務設計,難以跨異質操作狀態泛化;更近期的生成式 world model(如 RoboDreamer)雖具更強可擴展性與場景覆蓋,但主要為視覺預測最佳化,缺乏真實機器人執行所需的精確 3D 結構與動作接地,留下「可擴展預測模型」與「機器人操作所需的物理接地、可控動態」之間的落差。

-

main method：MoRE 將機器人 3D world model 形式化為動力系統 $\mathbf{s}_{t+1:t+H}=f_\theta(\mathbf{s}_t,\mathbf{a}_t,\mathbf{s}_{t-H':t-1},\mathbf{a}_{t-H':t-1})$,場景狀態 $\mathbf{s}_t$ 表示為 3D 點雲,動作空間 $\mathcal{A}$ 也以幾何為中心設計——不同於既有工作以關節指令、末端執行器姿態或稀疏關鍵點作為動作條件,MoRE 將每個動作表示為「工具」(任何由機器人本體直接驅動、且可透過正向運動學計算其狀態的幾何體,如夾爪、靈巧手、廚具或日常工具)的完整 3D 狀態點雲,將 world model 與具身運動學解耦,支援跨具身遷移與多工具泛化。核心架構為 Mixture-of-Experts 動態建模:場景與動作點雲經場景編碼器與動作編碼器融合為統一表徵 $\mathbf{z}_t$,透過閘控函數 $g_\theta$ 預測 one-hot 路由向量,選擇性啟動對應的專家動態模型。三個專家分別針對不同物理狀態設計:(1) 剛體專家(Rigid Expert)——剛體動態完全由全域 6 自由度剛體變換 $(\mathbf{R}_\tau,\mathbf{t}_\tau)\in SE(3)$ 刻畫,專家透過內部頭部預測一系列變換,再以剛體 warping 輸出未來場景點雲,此參數化方式強制維持剛性與全域一致性,相較自由形式點解碼降低假設空間並提升穩定性;(2)(3) 兩個可變形專家(Deformable Experts)——分別針對抓握式(擠壓、拉伸等力導致的形變)與非抓握式(推、滑等接觸導致的形變)互動,架構相同但參數與訓練分開,預測逐點位移量並疊加至當前狀態輸出未來場景。模型刻意省略「剛體抓握」專家,因為當滑動可忽略時剛體抓握的物理不確定性有限,既有 world model 已能良好建模。訓練時採用自滾動策略(self-rolling)以匹配推論時行為並緩解分布偏移:從當前場景狀態預測下一步,再將預測結果回饋作為輸入預測後續步驟,自迴歸展開整個 horizon,梯度在回滾預測處斷開,損失則計算於整個 rollout horizon,目標函數結合重建損失與路由交叉熵損失。推論時以完全自迴歸方式展開,每步預測後將結果附加至歷史緩衝區用於下一步預測。MoRE 進一步作為 Model Predictive Control (MPC) 迴路中的預測動態:每個控制步驟取樣一組候選動作序列,以 world model 展開得到預測軌跡,以任務特定代價(如預測終端場景與目標場景間的 Chamfer Distance)評估各軌跡並選擇最低代價方案,僅執行該方案第一個動作,觀測下一狀態後重新規劃;若有障礙物(如多物體操作場景)則額外加入碰撞避免代價項。

-

和以往方式的差異：既有 3DGS-based World Action Model(如本頁第 2 類已收錄的 GSWAM)或既有神經動態模型(AdaptiGraph、ParticleFormer)多為單一材質類型或任務設計的特化模型,在跨物理狀態泛化時表現明顯劣化;既有以單一單體 transformer 處理所有互動的方案(論文消融中的 Vanilla*)難以同時學習並最佳化剛體與可變形兩種截然不同的動力學約束。MoRE 的關鍵洞察是「規模化本身不足以泛化,必須搭配物理知情的混合運動專家」:與既有 Mixture-of-Experts 做法(論文消融中的 Implicit MoE,將專家特化隱式嵌入 transformer、採用共享的位移式輸出表示)相比,MoRE 採用顯式路由搭配各物理狀態專屬的歸納偏誤(剛體專家強制 SE(3) 變換、可變形專家自由形式位移),而非讓容量隱式分配去捕捉異質動態。

-

（已插入論文概覽圖 Fig.1（MoRE 整體任務示意）於 Abstract 後方，Fig.2（MoRE 架構總覽）於本節前方）

![Figure]({{ site.baseurl }}/assets/images/2611.25336_pipeline.png)
*Figure 2：MoRE 總覽。給定當前與歷史物體狀態與動作（以點雲表示），先以兩個編碼器將場景與執行者輸入編碼為點 token；顯式閘控網路在多個專門物理狀態專家中選擇，各自針對不同物理狀態量身打造，以預測下一個 3D 物體狀態。P = 可抓握，NP = 非抓握。*

### Result

-

在動態預測準確度比較中(表 2),MoRE 與 AdaptiGraph、ParticleFormer 等以可變形物體建模為主的神經動態模型、以及各自物理狀態領域專屬訓練的特權專家(privileged experts)比較:既有方法僅在其目標類別內表現良好,難以泛化至不同互動類型與物理屬性;MoRE 的 MoE 模型不依賴測試時特權互動標籤,卻能達到與領域專屬專家相當的表現,顯示共享表徵與路由機制能有效支援異質操作動態的專門化。與 2D 特徵式 world model DINO-WM 比較,由於逐點 RMSE 不可直接比較,改以 Chamfer Distance 評估:MoRE 達 0.048,優於 DINO-WM 的 0.071;在模擬中以多樣物體與末端執行器進行的 10 次 MPC 評估中,MoRE 成功率達 50%,DINO-WM 僅 20%。與 PointWorld 在 DROID 真實資料上比較(表 4,使用 PointWorld 直接在 DROID 上訓練的模型,僅評估被操作物體點而非全場景光流),MoRE 在全部三種情境下均表現更佳,展現對真實世界物體動態的強健泛化能力。消融研究(表 3)顯示:以單一專家建模所有物理狀態導致表現顯著下降,難以同時捕捉剛體與可變形行為;隱式路由(軟性組合各專家輸出而非監督式二元閘控)進一步降低幾何準確度與物理一致性;Implicit MoE(將專家特化隱式嵌入 transformer、共享位移式輸出表示而非顯式運動專家)在所有物理狀態下均表現較差;移除自滾動訓練、僅依賴 teacher forcing 則導致預測穩定性下降,尤其在接觸豐富的可變形互動上更明顯。真實世界 MPC 實驗涵蓋剛體箱子推動與可變形玩具樹懶姿態匹配任務,目標以物體點雲指定,MPC 代價為預測與目標點雲間的雙向 Chamfer Distance:MoRE 相較 Heuristic MPC(假設所有物體點跟隨末端執行器平移)與 Vanilla*(無運動專家與路由的單一 transformer world model)持續達到更低的 CD,顯示物理知情、基於專家的 3D world model 能帶來更精確的長 horizon 預測與更有效率的 MPC。

-

result 是否公正：論文明確區分「特權專家」(灰色標示,假設測試時已知互動類型的領域專屬基準)與 MoRE 的統一 MoE 模型(不依賴此類特權標籤),誠實呈現「MoRE 達到與特權專家相當、而非全面超越」的結果,避免誇大比較公平性。消融實驗(表 3)系統性拆解自滾動訓練、顯式 vs. 隱式路由、單一專家 vs. 多專家等設計選擇,支持各架構決策的必要性。然而論文也坦承模擬 MPC 絕對成功率偏低(MoRE 50%、DINO-WM 20%),並說明這反映評測情境本身的困難度(長 horizon rollout 誤差會累積),而非誇大方法優勢;真實世界 MPC 實驗任務數量(剛體推動、可變形姿態匹配)相對有限,尚未涵蓋大規模任務多樣性。

### Limitation

-

論文明確列出的限制：(1) 目前方法聚焦於建模單一被操作物體的運動,尚未處理同時發生的多物體互動,將 MoRE 擴展至建模具有不同物理行為物體之間的多物體互動,是重要的未來工作方向;(2) MoRE 並未顯式表示細粒度物理屬性(如質量、摩擦力、彈性),這可能限制其區分外觀相似但內部狀態不同的物體的能力——例如空瓶與裝水的瓶子外觀相似但動態截然不同,論文指出將物理屬性估計整合進 world model,有望改善此類物體間互動的預測能力與泛化表現。

### Related work

-

論文將既有機器人動態模型分為三類並與之比較:(1) Physics-Based Dynamics Models——基於可微分模擬器的方法(PhysTwin、PhysGaussian)可支援長 horizon rollout,但需要繁重系統辨識與昂貴最佳化;(2) Learning-Based Dynamics Models——從資料直接學習動態、省去顯式系統辨識的方法(AdaptiGraph、ParticleFormer 等),多數針對特定材質類型、工具或任務設計,限制了跨異質操作狀態的泛化能力;(3) Foundation Robotic World Models——更近期的生成式 world model 提供更強可擴展性與場景覆蓋,但主要為視覺預測最佳化,缺乏精確 3D 結構與動作接地。MoRE 受「以互動為中心的動態建模」(interaction-centric dynamics modeling)與既有 Mixture-of-Experts 架構啟發,將兩者結合應用於機器人動態建模。本頁第 2 類「Robot-Specific Action-Conditioned World Models」已收錄的 GSWAM(3D Gaussian Splatting-based World Action Model)同樣處理 3D 空間建模但聚焦幾何一致性與跨視角對齊,而非物理狀態路由;DepthWorld 聚焦密集深度監督;MoRE 則是首個明確以「物理狀態」(剛體/可變形、抓握/非抓握)而非幾何表示法作為專家劃分軸線的工作,與既有 3D world model 路線形成互補視角。

### Conclusion

-

綜合評價：MoRE 同時滿足本次選文的三項標準——(1) top-conference 接受：確認獲 **CoRL 2026** 接受(論文留言欄位明確標註 "Accepted to CoRL 2026");(2) 知名學術團隊出品:伊利諾大學香檳分校(UIUC)團隊完成,獲 NSF 多項經費與 NVIDIA Academic Grant Program 支持;(3) 方法論真正創新:首次以「物理狀態」(剛體 vs. 可變形、抓握 vs. 非抓握)而非既有工作慣用的幾何表示法或任務特定設計,作為 Mixture-of-Experts 路由的組織原則,搭配顯式路由與狀態專屬歸納偏誤(剛體專家強制 SE(3) 變換、可變形專家自由形式位移),讓單一模型能同時捕捉異質物理行為、同時保留各狀態特有先驗,而非既有單體模型或隱式 MoE 路線的增量改進。在跨物理狀態泛化、真實世界 MPC 閉環控制兩項關鍵指標上均有實證提升,對接觸豐富、材質異質的機器人操作場景具有高度參考價值。

-

與其他重要文章的關係：MoRE 可歸入本頁第 2 類「Robot-Specific Action-Conditioned World Models」,與同類別已收錄的 GSWAM(3D Gaussian Splatting-based)、DepthWorld(密集深度監督)形成直接比較群組——這些方法共同關注「如何讓 world model 具備精確 3D 空間結構」,但切入點互補:GSWAM 著重幾何一致表示法的壓縮,DepthWorld 著重深度監督訊號的挖掘,MoRE 則著重物理狀態感知的專家路由設計。也可與本頁已收錄的 PointWorld 比較(表 4 直接對照),顯示 MoRE 在真實世界物體動態泛化上的優勢。ROCm/AMD 在此領域尚待補強的部分:MoRE 的核心機制——以閘控函數在多個物理狀態專家間做 one-hot 路由、並對不同專家分支(剛體 SE(3) 變換頭 vs. 可變形自由形式位移頭)做不同形狀的張量運算,對硬體後端提出了「同一批次內動態路由至不同計算圖分支」的條件式運算排程需求,這與傳統稠密前向推論有質的差異;論文使用 NCSA 的 Delta 與 Delta AI 計算資源訓練,並獲 NVIDIA Academic Grant Program 支持,目前公開資訊未提及其訓練/推論後端是否可移植至 ROCm 生態,這是可以向作者社群進一步查證、並評估 AMD GPU 平台在此類「多物理狀態 Mixture-of-Experts world model」訓練與 MPC 部署管線上效能定位的方向。
