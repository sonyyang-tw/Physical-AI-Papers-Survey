---
layout: paper
title: "BitVLA: 1-bit Vision-Language-Action Models for Robotics Manipulation"
section: vla
page_id: "2506075301"
permalink: /zh/vla/bitvla-1-bit-vision-language-action-models-for-robotics-manipulation-2506075301/
---

### Abstract

將強大的 Vision-Language-Action(VLA)模型部署於邊緣裝置,長期受限於其龐大的模型規模。本論文採取「部署導向」的 VLA 訓練視角——透過模型設計與最佳化本身追求效率,而非僅仰賴事後壓縮。作者提出 BitVLA,首個完全原生的 1-bit VLA 模型,其每一個參數皆為三元值 {-1, 0, 1}。BitVLA 建立於公開的 1-bit LLM BitNet b1.58 2B4T 之上,訓練為 vision-language-action policy,繼承 1-bit 預訓練的精簡性同時保留強勁的任務表現。為進一步縮減視覺骨幹的記憶體佔用,作者提出 Quantize-then-Distill,一套訓練後量化感知訓練策略,將全精度視覺編碼器壓縮至 1.58-bit 權重,並以全精度教師模型引導表徵對齊。在模擬 benchmark 與真實世界任務上,BitVLA 達到與全精度 OpenVLA-OFT 基線相當的表現,同時記憶體減少 11.0 倍、端到端延遲降低 4.4 倍。論文已於 2026 年 9 月確認獲 CoRL 2026 接受(Spotlight),作者團隊來自中國科學院計算技術研究所 AI 安全重點實驗室與中國科學院大學。

### Method

- **要解決的問題**:現有 VLA 模型(如 π0、OpenVLA-OFT)普遍擁有數十億參數,在記憶體受限的邊緣機器人平台上難以部署;既有解法多半是對已訓練好的全精度模型做事後量化壓縮,但論文指出直接對強全精度骨幹做 1-bit 訓練後量化容易導致顯著精度衰退,因此效率與精度之間的取捨並未在訓練階段被系統性地共同設計。

- **Main method**:BitVLA 以公開的 1-bit LLM BitNet b1.58 2B4T 作為語言骨幹,搭配 SigLIP-L 視覺編碼器(224×224 解析度,僅 256 個視覺 token 以提升效率),視覺特徵透過輕量兩層 MLP connector 投影至語言嵌入空間。訓練分為三階段:第一階段為多模態訓練(1-bit LLM + 全精度視覺編碼器);第二階段為 Quantize-then-Distill——將視覺編碼器壓縮至 1.58-bit 權重與 INT8 激活值,由全精度教師模型引導表徵對齊損失,僅額外引入 O(n) 量級的純量乘法,核心運算從浮點數 MAC 轉為整數累加;第三階段為大規模跨具身機器人軌跡的機器人訓練。權重採用 absmean 量化器量化為三元值,激活值採用逐 token absmax 量化器量化為對稱 INT8。

- **和以往方式的差異**:與既有事後壓縮方法(如對 OpenVLA/OpenVLA-OFT 套用 bitsandbytes INT8/INT4 量化)不同,BitVLA 將低位元約束直接整合進訓練流程本身,而非僅在訓練完成後壓縮,因此即便在極端的三元權重限制下仍能維持與全精度模型相當的任務表現;論文顯示 BitVLA 在記憶體遠低於 4-bit 量化版 OpenVLA-OFT(不到三分之一)的情況下,達成相當的表現水準,凸顯訓練期效率-精度協同設計相對事後量化的優勢。

- **關鍵方法圖**:見下方嵌入圖片——第一張圖呈現論文核心訴求總覽:BitVLA 是首個完全原生的 1-bit VLA 模型,每個參數皆為三元值,透過 Quantize-then-Distill 階段將視覺編碼器壓縮至 1.58-bit 權重與 INT8 激活值,在性能上超越同等參數量的 π0、接近規模更大的 OpenVLA-OFT,同時僅需 1.4GB 記憶體,較 OpenVLA-OFT 快 4.4 倍;第二張圖展示 BitVLA 整體架構——BitNet b1.58 2B4T 語言骨幹、SigLIP-L 視覺編碼器、MLP connector 與動作頭的統一多模態 policy 流程。

![Figure]({{ site.baseurl }}/assets/images/2506.07530_bitvla_teaser.png)

_Figure 1: BitVLA 核心訴求——首個完全原生 1-bit VLA 模型,每個參數皆為三元值,僅需 1.4GB 記憶體並較 OpenVLA-OFT 快 4.4 倍_

![Figure]({{ site.baseurl }}/assets/images/2506.07530_bitvla_overview.png)

_Figure 2: BitVLA 整體架構總覽——BitNet b1.58 2B4T 語言骨幹搭配 SigLIP-L 視覺編碼器、MLP connector 與統一多模態 policy 的動作生成流程_

### Result

- **主要增強部分**:在 LIBERO 模擬 benchmark 上,BitVLA 在未經機器人預訓練的情況下於 LIBERO-Long 達成 87.6% 成功率,較有預訓練版本僅低 5.2 個百分點;相較 3B 參數規模的強基線 π0 與 SmolVLA,BitVLA 在 LIBERO-Long 上超越 π0 達 7.6 個百分點。與規模更大的 OpenVLA-OFT 相比,BitVLA 在整體 LIBERO 表現上僅低 1.1 個百分點,卻擁有 11 倍更小的記憶體佔用(僅需 1.4GB,可在如 NVIDIA GeForce RTX 3050 Ti Laptop GPU(4GB)等消費級 GPU 上部署)。在推論效率上,BitVLA 於 NVIDIA A100 GPU 上達成 73 毫秒延遲與 341.1 Hz 吞吐量,大幅優於 OpenVLA-OFT+(321 毫秒、77.9 Hz)與 RDT-1B(297 毫秒、84.1 Hz),較 OpenVLA-OFT+ 快約 4.4 倍,甚至優於 π0(86 毫秒)與 Diffusion Policy(90 毫秒)。與事後量化方法相比,BitVLA 在記憶體不到 4-bit 量化版 OpenVLA-OFT 三分之一的情況下達到相當表現。消融實驗顯示,Quantize-then-Distill 階段僅造成 5 個 VQA benchmark 平均準確率 1.5 個百分點的下降,同時將視覺編碼器記憶體從 0.8GB 降至 0.1GB;移除表徵對齊損失會使平均準確率從 50.8% 大幅降至 42.4%,顯示該損失對保留多模態能力至關重要。

- **結果是否公正**:論文在 LIBERO 模擬 benchmark(四個子套件:Spatial、Object、Goal、Long)與真實世界任務上均進行評測,並與多種參數規模相近及更大的基線(π0、SmolVLA、OpenVLA、OpenVLA-OFT、RDT-1B、Diffusion Policy)比較,同時提供與事後量化方法的直接對照、消融實驗與 t-SNE 表徵視覺化分析,實驗設計較為全面;惟預訓練資料規模(約 100 萬筆樣本)相對有限,論文也坦承此點可能限制更廣泛任務與具身的泛化能力。

### Limitation

- **已知 limitation**:論文明確指出三項限制。其一,BitVLA 依賴量化感知訓練(quantization-aware training),其產生的參數與激活值分佈與全精度模型不同,因此直接對強全精度 LLM/VLM 骨幹做事後 1-bit 量化可能導致顯著精度衰退——這限制了 BitVLA 作為任意全精度骨幹「即插即用」轉換方案的適用性。其二,由於資源有限,BitVLA 僅以約 100 萬筆樣本進行預訓練,雖足以證明可行性與效率優勢,但要在更廣泛的任務、環境與機器人具身上實現強泛化能力,仍需更大規模的機器人預訓練。其三,論文指出此低位元設計轉變了核心運算的算術特性(從浮點 MAC 轉為整數累加),這雖有利於未來硬體-演算法協同設計,但也意味著要充分發揮優勢仍需搭配專屬的三元×INT8 核心運算加速器。

- **從 result 來看的弱項**:即便 BitVLA 整體表現已與全精度 OpenVLA-OFT 相當,在 LIBERO 整體表現上仍有 1.1 個百分點的差距,顯示極端量化仍無法完全無損;此外,論文的真實世界評測與消融設計雖涵蓋多面向,但預訓練資料規模受限於資源,未能進一步驗證大規模機器人預訓練下量化模型的擴展行為是否會出現額外的效能瓶頸。

### Related work

- BitVLA 與本頁「Efficiency」主題下聚焦 VLA 推論效率與模型壓縮的既有論文(如 VLA-Adapter 的極小規模範式、EcoVLA 的 device-edge 協同推論、Offline Semantic Guidance for Efficient VLA Policy Distillation 的蒸餾方法)同樣以邊緣部署為核心動機,但 BitVLA 的貢獻更為激進——它並非透過蒸餾或架構精簡達成效率提升,而是將模型參數本身約束為三元值,是目前已知首個完全原生的 1-bit VLA,在效率-精度協同設計的光譜上處於極端一端。
- 與既有訓練後量化方法(對 OpenVLA、OpenVLA-OFT 套用 bitsandbytes INT8/INT4)相比,BitVLA 展示訓練期原生低位元設計相對事後壓縮的系統性優勢,此對照實驗本身即是對「效率應該在訓練時或部署時解決」這一設計哲學問題的直接回應。
- 判斷值得 survey 的程度:中高。BitVLA 已確認獲 CoRL 2026 接受為 Spotlight 論文,針對 VLA 邊緣部署這一實務上日益重要的課題提出目前已知最激進的原生低位元解法,且公開釋出程式碼與模型權重(含專屬推論框架 robot.cpp),具備可驗證性與社群影響力。

### Conclusion

- **綜合評價**:BitVLA 針對 VLA 模型邊緣部署的記憶體瓶頸,提出首個完全原生的 1-bit VLA 模型與配套的 Quantize-then-Distill 訓練策略,在大幅縮減記憶體(11.0 倍)與延遲(4.4 倍)的同時,於模擬與真實世界任務上維持與全精度強基線相當的表現,是訓練期效率-精度協同設計在具身智能領域的代表性成果。
- **與其他重要文章的關係**:BitVLA 可視為本頁「Efficiency」主題中最激進的一端代表作,與同類別的蒸餾式/架構精簡式效率方法形成互補的設計光譜。ROCm/AMD 在此領域值得關注之處:BitVLA 論文明確指出三元權重+INT8 激活值的運算模式將核心運算從浮點 MAC 轉為以整數加法為主、僅需 O(n) 量級浮點縮放的架構,這對底層加速器的整數運算核心設計、量化感知訓練在非 NVIDIA 硬體上的支援成熟度,以及是否能有效利用 ROCm 軟體棧中既有的低位元推論與訓練基礎設施,提出了具體的效能驗證與生態系拓展需求;隨著邊緣機器人平台對三元/低位元 VLA 模型的需求成長,及早驗證此類原生量化訓練流程在 ROCm 上的相容性與效能,將是值得關注的方向。
