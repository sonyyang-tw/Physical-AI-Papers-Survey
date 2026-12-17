---
layout: paper
title: "RoboTTT: Context Scaling for Robot Policies"
section: vla
page_id: "2607152750"
permalink: /zh/vla/robottt-context-scaling-for-robot-policies-2607152750/
---

### Abstract

-

目前多數最先進的機器人基礎模型僅以單一時間步或短歷史（通常 2 至 8 幀）的視覺運動情境 (visuomotor context) 運作。這與大型語言模型將情境長度視為重要擴展軸線的發展路線形成對比。本文提出 Test-Time-Training Robot Policies（RoboTTT），一個機器人模型與訓練配方，將視覺運動情境擴展至 8,000 個時間步，比既有最先進策略長三個數量級，且不增加推論延遲。在此情境長度下，RoboTTT 展現出新的機器人能力：從單一人類示範影片進行一次性情境內模仿 (one-shot in-context imitation)、即時線上策略改善 (on-the-fly policy improvement)、對擾動的強健性，以及在多階段長 horizon 任務上更出色的表現。論文也首次觀察到，隨著預訓練情境長度的擴展，閉環 (closed-loop) 表現呈現穩定提升的規律。核心方法是將 Test-Time Training (TTT) 整合進如 Vision-Language-Action (VLA) 策略等機器人基礎模型中，使其成為一個遞迴狀態由「快速權重 (fast weights)」構成的序列模型。在具挑戰性的真實機器人操作任務上，RoboTTT 相較單步情境基準線整體表現提升 87%，並完整完成一項耗時超過五分鐘、橫跨十個階段的組裝任務，是所有對照方法都從未達成的成果。以 8K 時間步訓練的 RoboTTT 相較以 1K 時間步預訓練的同一模型表現高出 62%，顯示情境長度是機器人基礎模型的一條新擴展軸線。本文由 NVIDIA、史丹佛大學與德州大學奧斯汀分校合作完成，獲 **CoRL 2026 Best Student Paper Award**，並入選 21 篇 Oral 論文之一及 Best Paper Award 六篇決選論文之一。

![Figure]({{ site.baseurl }}/assets/images/2607.15275_teaser.png) ![Figure]({{ site.baseurl }}/assets/images/2607.15275_architecture.png)

### Method

-

要解決的問題：多數 VLA 與部分 World Action Model (WAM) 僅以當前觀測或少數幾個連續觀測（通常 2 至 8 幀）作為條件，缺乏足夠的視覺運動情境來支援「情境內學習」(in-context learning)、「即時線上改善」(on-the-fly policy improvement) 與「長 horizon 多階段任務」所需的長期記憶能力。簡單地將大量過去觀測串接輸入（naive history concatenation）不僅無法可靠改善表現，反而可能引入虛假相關性 (spurious correlation)，讓機器人在推論時陷入分布外狀態；而將整段 rollout 歷史以自迴歸方式處理雖能捕捉長期依賴，但 KV cache 推論延遲會隨情境長度線性增長，難以在真實機器人上長時間部署。

-

main method：RoboTTT 建立在 GR00T N1.7（VLM backbone + Diffusion Transformer 動作頭）之上，在其 16 層 DiT 的自注意力/交叉注意力層之後各加入一層 TTT (Test-Time Training) 層。注意力層在單一時間步內運算，TTT 層則沿時間維度運算：將每個時間步的暫存器 token (register token)、本體感覺 token 與雜訊動作 token 的注意力輸出串接後，輸入 TTT 層計算「快速權重 (fast weights)」的更新（以梯度下降最小化快速權重損失 $\mathcal{L}_{FW}$）與輸出（以更新後的快速權重對查詢 token 做預測）。與一般「慢速權重」（僅在訓練期間更新、推論時凍結）不同，快速權重在訓練與推論階段皆持續以梯度下降更新，將歷史壓縮進參數空間本身，而非依賴 KV cache 儲存所有過去的 key/value。為保留預訓練 VLA 的既有能力，RoboTTT 從基礎模型權重初始化，並採用可學習的 tanh 閘控機制，讓 TTT 層的貢獻在訓練初期趨近於零，逐步調整其影響力。訓練上採用「序列動作強制」(sequence action forcing)：對序列中每個動作片段獨立採樣雜訊程度（而非整段序列共用同一雜訊水準），並搭配「截斷式時間反向傳播」(truncated backpropagation through time, TBPTT)——將輸入序列切分為多個區段，梯度僅在區段內傳播，但快速權重本身會跨區段延續，使得 GPU 記憶體需求由區段長度決定而非總序列長度，讓訓練情境長度可任意擴展。基於此架構，RoboTTT 進一步支援「情境內人類影片模仿」（將人類示範影片序列與機器人軌跡序列配對，影片部分僅更新快速權重而不提供模仿目標的梯度）與「DAgger 蒸餾」（將 DAgger 式的「失敗-修正」映射蒸餾進快速權重：序列訓練中所有已執行動作，包含次優的機器人動作本身，都用來更新快速權重，但模仿損失僅計算在人類修正動作上，使模型學會在失敗後產生修正，而非單純模仿孤立的修正動作）。

-

和以往方式的差異：與既有「單步情境」VLA（如標準 GR00T N1.7）、簡單串接少數歷史幀的短情境方法，以及將整段 rollout 自迴歸處理的長情境方法相比，RoboTTT 不依賴 KV cache 隨情境線性增長的推論成本，而是以「遞迴狀態 = 快速權重，由梯度下降更新」的方式維持固定推論成本；相較於 Gated DeltaNet (GDN) 這類線性複雜度的循環記憶（以線性關聯更新規則壓縮歷史，且不含測試時梯度下降），RoboTTT 的非線性快速模型（兩層 MLP）配合測試時梯度下降，被論文認為是更具表達力的歷史壓縮器，尤其在高密度、重複性強的機器人觀測/動作串流中更能萃取結構。

-

（已插入論文概論圖 Fig.1（模型情境擴展能力示意）與 Fig.2（模型架構、訓練、推論流程）於本節前方）

### Result

-

在 YAM 雙臂機器人平台上的三項長 horizon 多階段組裝任務（Pup Go Car 玩具車組裝、Circuit 電路板組裝、Gear Bot 十階段齒輪組裝）中，RoboTTT 達成平均任務完成分數 79%，相較單步情境基準線 GR00T N1.7（42%）高出 87%，相較最佳基準線 GDN（56%）高出 41%；在每項任務上皆取得最多的完全成功試驗次數。在耗時五分鐘的 Gear Bot 十階段組裝任務上，RoboTTT 達成 2/10 次完全成功，而所有基準方法皆為 0/10。情境長度擴展實驗顯示，隨著預訓練情境長度自 128 增加至 8K 時間步，RoboTTT 的閉環表現持續穩定提升，在 8K 時達到 71.5% 的任務完成分數，相較以 1K 預訓練高出 63%，相較最佳短情境基準線高出 57%，且無飽和跡象；相對地，GDN 並未展現此擴展規律。一次性情境內模仿實驗中，RoboTTT 在 Circuit 任務上以一支未見過組態的人類示範影片為條件，達成 65% 任務完成分數與 6/10 次完全成功，而 GDN 完全失敗（0/10）。擾動強健性實驗顯示，在移除已安裝的屋頂或輪胎等擾動情境下，RoboTTT 的恢復成功率（屋頂 15/20、輪胎 18/20）優於或相當於 GDN（13/20、18/20），且明顯優於短情境基準線（最多 10/20）。DAgger 蒸餾實驗顯示，標準 DAgger 微調平均僅提升 9%，而 DAgger 蒸餾在 RoboTTT 上帶來 36% 的平均改善（GDN 為 29%），顯示次優機器人動作本身作為「情境」（而非模仿目標）具有實質價值。

-

result 是否公正：對照組（GR00T N1.7、GR00T N1.7 Hist.、GDN）皆為同一基礎模型/相同訓練資料量下的受控比較，區分「歷史串接是否有幫助」與「快速權重更新機制」兩個變因，並提供清楚的消融實驗（序列動作強制、TTT 線性 vs. MLP、token 類型逐步添加）支持各設計選擇的必要性；但所有真實機器人評測樣本數偏小（每任務 20 次試驗，Gear Bot 僅 10 次），且實驗皆由作者自行於自建 YAM 平台上進行，缺乏獨立第三方復現。

### Limitation

-

論文明確列出的限制：(1) 擴展訓練情境長度會增加訓練成本，未來工作可採用更新的 TTT 訓練技術（如 TNT）以緩解；(2) 雖然論文提出了將 TTT 整合進機器人基礎模型的原則性方法，但尚未探索針對機器人任務特化的 TTT 訓練目標（相對於視覺領域已有相關探索）；(3) 儘管 RoboTTT 大幅提升任務表現，但並未能處理部署中遇到的所有失敗模式，論文指出結合強化學習以直接最佳化任務成功率是自然的後續方向。從 Result 來看，弱項還包括：在情境長度低於 1K 時，RoboTTT 雖仍優於 GDN，但表現不及其長情境版本，論文將此歸因於 rollout horizon 超過訓練情境窗口，導致推論時快速權重更新與位置編碼都延伸至訓練未見過的範圍。

### Related work

-

論文將自身定位於三條相關研究主線：(1) Long-Context Policies（長情境策略）——多數 VLA/WAM 僅用單步或少數幀觀測，既有延伸觀測窗口的方法（如壓縮視覺語言 token、預測過去動作、快取並閘控歷史 token）仍受限於固定情境大小，而自迴歸處理整段 rollout 歷史的方法則面臨 KV cache 延遲隨情境線性增長的部署瓶頸；(2) Test-Time Training——首先應用於語言建模，近期已在影片生成、電腦視覺、3D 重建等序列性模態展現潛力，論文指出雖然機器人領域已有工作使用「test-time training」一詞，但多數並非採用快速權重機制，而是在測試任務上收集額外資料微調整個模型，與本文方法不同；(3) Robot Foundation Models——當前機器人基礎模型普遍以預訓練 VLM 為基礎疊加動作生成模組（自迴歸 token 化或 diffusion/flow-matching 動作頭），RoboTTT 原則上可作為任何此類架構的即插即用模組，本文則以 flow-matching 的 GR00T N1.7 為預設骨幹進行驗證。本頁第 4 類「Memory, History-Awareness & Long-Horizon Control」已收錄的 MemoryVLA、MemoryVLA++、Explicit Language Memory 等論文皆處理長 horizon 記憶問題，但多採用顯式語言記憶或 latent memory bank 設計；RoboTTT 則是少數將「測試時梯度下降更新的快速權重」引入 VLA 序列建模的工作，與既有記憶機制路線形成明確區隔，值得作為交叉比較對象持續追蹤。

### Conclusion

-

綜合評價：RoboTTT 同時滿足本次選文的三項標準——(1) top-conference 接受：獲 **CoRL 2026 Best Student Paper Award**，並入選 21 篇 Oral 論文及 Best Paper Award 六篇決選論文之一；(2) 科技大廠/知名實驗室出品：NVIDIA GEAR 團隊與史丹佛大學、德州大學奧斯汀分校合作；(3) 方法論真正創新：將 Test-Time Training 的快速權重機制系統性整合進 VLA 的 DiT 動作頭，搭配序列動作強制與截斷式時間反向傳播訓練配方，首次在機器人基礎模型上展示「情境長度」可作為一條獨立的擴展軸線，而非既有「短歷史串接」或「記憶模組」路線的增量改進。對於長 horizon、多階段、需要情境內學習與即時修正能力的機器人應用場景，具有高度參考價值。

-

與其他重要文章的關係：RoboTTT 座落於本頁第 4 類「Memory, History-Awareness & Long-Horizon Control」，可與 MemoryVLA / MemoryVLA++（Cognition-Memory-Action 框架與 world-model imagination）、Explicit Language Memory（顯式語言記憶）、MEM（Physical Intelligence 的多尺度具身記憶）形成直接比較群組——這些方法多以「外部記憶模組」或「顯式語言摘要」處理長 horizon 問題，而 RoboTTT 將記憶內化為可梯度更新的模型參數本身，是路線上的明確區隔。也可與基礎模型 GR00T N1（本頁「基礎/參考模型」）比較：RoboTTT 直接建立在 GR00T N1.7 之上，顯示其作為「即插即用」擴展模組的定位。ROCm/AMD 在此領域尚待補強的部分：RoboTTT 的核心機制——在 DiT 每一層插入 TTT 層並於訓練與推論階段皆執行梯度下降更新——對硬體側提出了「訓練與推論階段皆需高效執行二階梯度運算（gradients of gradients）」與「截斷式時間反向傳播下的記憶體管理」的雙重要求，這與一般僅需前向推論的部署情境有質的差異；論文使用 16 張 NVIDIA GB200 GPU 進行預訓練，目前公開資訊未提及其訓練/推論後端是否可移植至 ROCm 生態，這是可以向作者/社群進一步查證、並評估 AMD GPU 平台在此類「測試時梯度下降」機器人策略訓練與部署管線上效能定位的方向。
