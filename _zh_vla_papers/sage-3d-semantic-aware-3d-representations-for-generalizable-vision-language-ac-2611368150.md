---
layout: paper
title: "SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models"
section: vla
page_id: "2611368150"
permalink: /zh/vla/sage-3d-semantic-aware-3d-representations-for-generalizable-vision-language-ac-2611368150/
---

### Abstract

Vision-Language-Action(VLA)模型在語言條件化機器人操作任務上展現強大潛力,但其仰賴 2D 視覺骨幹的設計限制了對深度、空間關係與接觸豐富動作的精確推理。作者提出 SAGE-3D,一套語意感知的 3D VLA 框架,將幾何結構與任務語意對齊以進行指令條件化的動作預測。受表徵分析啟發,作者的核心洞察是:有效的 3D VLA policy 同時需要可遷移的幾何線索與指令相關的語意接地——幾何資訊不應作為孤立模態注入,而應圍繞任務相關的物件、關係與可供性(affordance)來組織。為實現此設計,SAGE-3D 提出 3D Semantic-Aware Feature Generator(SAFG),整合 RGB 語意、深度資訊與任務指令以產生 3D Reasoning Token,這些 token 透過 FiLM 式幾何條件化解碼器注入動作頭,使語意感知的空間語境直接調製動作生成。模擬與真實世界操作上的大量實驗顯示,SAGE-3D 提升整體 benchmark 表現與訓練效率,在空間需求較高的任務上增益最大,並在 LIBERO-Spatial 上達到 100% 成功率,建立新的 state-of-the-art,也是作者所知首個在此 benchmark 上達到飽和的結果。論文已確認獲 CoRL 2026(第十屆機器人學習大會)接受,作者團隊來自西湖大學、浙江大學、西安交通大學、鄭州大學、香港科技大學(廣州)與北京智源研究院(BAAI)。

### Method

- **要解決的問題**:主流 VLA 模型(如 π0、OpenVLA)仰賴 2D 視覺骨幹處理視覺觀測,對深度、空間關係與接觸豐富動作的精確推理能力有限。既有嘗試引入 3D 資訊的方法,要嘛將幾何作為獨立模態與視覺 token 簡單拼接,要嘛僅依賴隱式的場景流(scene flow)表徵。作者透過表徵分析發現兩個關鍵問題:其一,隱式場景流表徵在分布外(OOD)場景下深度結構會明顯劣化,相較之下顯式幾何能保留更穩定的深度結構;其二,單純的幾何資訊本身並不足夠——幾何為中心的特徵可能過度強調視覺上顯著但與任務無關的區域,顯示有效的 3D VLA 需要同時具備可遷移的幾何線索與任務語意接地,而非將兩者分離處理。

- **Main method**:SAGE-3D 的核心是 3D Semantic-Aware Feature Generator(SAFG),整合 RGB 語意、單眼深度資訊與任務指令三者以產生「3D Reasoning Token」。具體而言,VLA 分支如常從視覺觀測與任務指令產生感知 token,SAFG 則平行處理 RGB 語意、單眼深度與指令以生成語意感知的 3D 推理 token,再透過對齊編碼器(alignment encoder)將這些 token 映射至動作解碼空間。與單純將幾何與視覺 token 拼接的既有做法不同,SAGE-3D 透過 FiLM(Feature-wise Linear Modulation)式幾何條件化解碼器,將 3D Reasoning Token 注入動作頭——產生的縮放與平移參數直接調製 policy 特徵,使任務相關的幾何資訊能直接影響動作生成,同時保留預訓練 VLM 的語意知識。作者並提供一個在機器人資料上預訓練的 SAFG,作為下游操作任務可重複使用的初始化權重。

- **和以往方式的差異**:既有 3D VLA 方法(如 3D-CAVLA、CogACT 等)多半將幾何視為獨立模態,以簡單拼接方式與視覺 token 融合,或僅依賴從動作監督中隱式學習的場景流表徵。SAGE-3D 的關鍵差異在於:(1)以顯式深度資訊取代隱式場景流,在分布外場景下提供更穩定的幾何結構;(2)不將幾何孤立處理,而是透過 SAFG 將 RGB 語意、深度與指令三者聯合編碼,使幾何表徵圍繞任務相關的物件與可供性組織,而非泛用的場景幾何;(3)採用 policy 端(而非 VLM 端)的 FiLM 式調製注入幾何資訊,實驗證實此注入策略效果優於 VLM 端注入或簡單拼接等替代方案。

- **關鍵方法圖**:見下方嵌入圖片——第一張圖為 SAGE-3D 總覽,對比既有方法與 SAGE-3D 整合語意感知 3D 基礎模型的設計,並展示其在模擬與真實世界皆取得更優越成功率。第二張圖展示 SAGE-3D 模型架構:VLA 分支產生感知 token,SAFG 平行處理 RGB 語意、深度與指令以生成 3D Reasoning Token,再透過對齊編碼器與 FiLM 式幾何條件化解碼器將其注入動作頭。

![Figure]({{ site.baseurl }}/assets/images/2611.36815_sage3d_teaser.png)

_Figure 1: SAGE-3D 總覽——相較既有 2D VLA 方法,SAGE-3D 整合語意感知 3D 基礎模型以耦合 3D 語意與空間幾何,在模擬與真實世界均展現更優越的成功率與 OOD 泛化能力_

![Figure]({{ site.baseurl }}/assets/images/2611.36815_sage3d_model.png)

_Figure 2: SAGE-3D 模型架構——3D Semantic-Aware Feature Generator(SAFG)整合 RGB 語意、深度與指令產生 3D Reasoning Token,透過 FiLM 式幾何條件化解碼器注入動作頭_

### Result

- **主要增強部分**:在 LIBERO 四個子套件(SPATIAL / OBJECT / GOAL / LONG)上,SAGE-3D 分別達到 100.0% / 99.8% / 99.2% / 97.0% 成功率,平均 99.0%,其中 LIBERO-Spatial 達到 100% 成功率,是作者所知首個使該 benchmark 飽和的結果。訓練效率方面,在相同訓練迭代數下,SAGE-3D 持續優於 OpenVLA-OFT 與 SF(Spatial Forcing)基線,增益在 GOAL 與 LONG 套件上最為明顯——這兩個套件分別對空間推理與長 horizon 誤差累積要求最高。在零樣本泛化的 LIBERO-Pro benchmark(涵蓋物件屬性、初始位置、語意、任務四種擾動類型)上,SAGE-3D 平均成功率達 44%,優於 OpenVLA-OFT 的 23% 與 MolmoAct 的 42%;相較 OpenVLA-OFT,在 Goal 與 Long 兩類擾動上分別取得 +31 與 +24 個百分點的最大增益。元件層級分析顯示,policy 端注入幾何資訊優於 VLM 端注入,而 FiLM 是測試過的融合機制中效果最強者,在 LIBERO-LONG 上達 97.0%;凍結的 SAFG 在 CALVIN ABC→D 的 500 幀零樣本夾爪距離排序任務上,相較原始 VLM 將精確準確率提升 12.07 個百分點、配對順序準確率提升 7.47 個百分點、Kendall's τ 提升 0.1495。在 AgileX 真實機器人平台上,SAGE-3D 相較 OpenVLA-OFT 在四項任務上均有提升:抓取右側蔬菜從 32.5% 提升至 65%、放置綠色積木從 67.5% 提升至 90%、光照變化下疊放玻璃杯從 20% 提升至 77.5%、雙臂抬鍋任務從 25% 提升至 45%。

- **結果是否公正**:論文在 LIBERO 四個子套件、零樣本 LIBERO-Pro 泛化 benchmark、CALVIN ABC→D 零樣本空間理解任務,以及 AgileX 真實機器人四項任務上進行多層次評測,並與 OpenVLA-OFT、Spatial Forcing(SF)、MolmoAct 等代表性基線比較,同時提供幾何資訊注入策略(VLM 端 vs. policy 端、拼接 vs. FiLM)的元件層級消融,實驗設計較為全面;惟真實世界評測任務數量(四項)與平台(AgileX 單一機器人)規模相對有限,100% 飽和 LIBERO-Spatial 的結果也意味著該 benchmark 本身可能已不足以區分未來更強方法的差異。

### Limitation

- **已知 limitation**:論文在 Conclusion and Limitations 中明確指出,SAGE-3D 引入額外的 3D 推理分支,相較標準 2D VLA 模型帶來額外運算開銷,作者以輕量化特徵生成與高效 token 注入機制緩解此問題,並提供在機器人資料上預訓練的 SAFG 作為可重複使用的初始化權重。此外,單眼深度估計誤差與單視角遮蔽可能透過模糊幾何結構與物件關係而損害 3D 推理品質,作者指出未來工作可探索蒸餾、特徵壓縮、更高效的 3D 表徵,以及多視角或感測器式深度線索等方向。

- **從 result 來看的弱項**:儘管 SAGE-3D 在多數任務上展現一致增益,其在 LIBERO-Spatial 上已達到 100% 飽和,後續若無更具挑戰性的 benchmark 變體,將難以進一步驗證方法在該維度上的優劣;真實世界評測的任務多樣性與試驗規模相對有限,且論文未提供在更多樣化真實機器人平台或更複雜接觸豐富任務上的驗證,其在真正高度遮蔽或多物體密集堆疊場景下的穩健性仍待進一步檢驗。

### Related work

- SAGE-3D 與本頁「Architecture Paradigms」主題下聚焦動作生成機制設計的論文(如 CoRE-VLA、FR-VLA)切入角度不同——後者關注動作解碼或力覺模態的融合方式,SAGE-3D 則聚焦於如何將 3D 幾何資訊以語意感知的方式注入 VLA 的感知與動作生成流程,可視為「輸入表徵設計」這一互補維度上的代表性工作。
- 論文在 Related Work 中將既有 3D-aware VLA 方法(如 3D-CAVLA、CogACT 系列)歸類為「隱式場景流表徵」或「幾何與視覺簡單拼接」兩類,並透過表徵分析實證指出這兩類方法在分布外泛化與任務相關性上的侷限,SAGE-3D 則是在兩者之間提出以語意為中心重新組織幾何表徵的第三條路徑。
- 判斷值得 survey 的程度:高。SAGE-3D 已確認獲 CoRL 2026 接受,在 LIBERO-Spatial 上達成首個飽和結果,方法論上對「幾何應如何被 VLA 使用」提出具體且經過消融驗證的設計原則(policy 端 FiLM 式注入優於 VLM 端或拼接式注入),且在模擬與真實世界雙重環境下均驗證有效,具有較高的代表性與可借鑑價值。

### Conclusion

- **綜合評價**:SAGE-3D 針對既有 3D VLA 方法「幾何資訊孤立注入」或「僅依賴隱式場景流」的侷限,提出以 SAFG 聯合編碼 RGB 語意、深度與指令、並透過 FiLM 式解碼器將語意感知幾何直接注入動作生成流程的系統性解法,在 LIBERO 全部四個子套件、零樣本泛化 benchmark、以及真實世界 AgileX 平台上均取得一致且顯著的成功率提升,尤其在 LIBERO-Spatial 上達成業界首個 100% 飽和結果。
- **與其他重要文章的關係**:SAGE-3D 可與本頁「Data, Benchmarks & Simulation」主題下強調 sim-to-real 與場景多樣性規模化的論文形成互補視角——後者聚焦資料與環境規模化,SAGE-3D 則聚焦於單一樣本內「如何萃取並利用幾何結構」這一表徵設計問題。ROCm/AMD 在此領域尚待補強之處:SAGE-3D 的訓練與推論流程涉及單眼深度估計、RGB 語意編碼、FiLM 式特徵調製三個異質計算環節的即時融合,這類「多模態特徵生成器 + 動作頭條件化調製」的混合架構,對底層深度學習框架在跨模態張量運算融合與輕量化推論最佳化上提出要求;隨著 3D 幾何感知逐漸成為 VLA 架構的標準配置之一,及早驗證此類語意感知幾何注入機制在 ROCm 軟體棧上的訓練與推論效能,將是值得關注的生態系拓展方向。
