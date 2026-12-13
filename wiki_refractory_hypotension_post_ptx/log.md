# Wiki Log

## [2026-05-07] init | Wiki 建立

建立 wiki_refractory_hypotension_post_ptx，主題為副甲狀腺部分切除後的頑固性低血壓。初始 ingest 11 篇文獻，產生 11 個 src_ 頁面、3 個 concept 頁面及 index。

Sources ingested:
1. Leiba 2013 — 嚴重持久低血壓 case series
2. Shinoda 1992 — 低血鈣誘發心衰竭
3. Sofronie 2018 — 高血壓正常化 + systematic review
4. Pizzarelli 1993 — PTX 後血壓長期追蹤
5. Shih 2013 — PTX 減少透析中低血壓
6. Kawashima 1990 — PTH 與血管平滑肌細胞內鈣
7. Campese 1989 — 鈣、PTH 與血壓綜述
8. Chesterton 2005 — BRS 與 CKD 血管運動不穩定
9. Chesterton 2010 — BRS 分類透析血流動力學
10. Petraki 2008 — 運動改善 BRS
11. Martinez-Alanis 2023 — 延遲序列法測量 BRS

Concepts created:
- concept_pth_cardiovascular_effects
- concept_post_ptx_hemodynamic_changes
- concept_baroreflex_sensitivity_ckd

## [2026-05-07] query | PTX 後 iPTH 過度抑制合併頑固性 IDH 治療策略

Query: 48 歲男性 ADPKD 透析 11 年，PTX 後 iPTH 過度抑制（17.5），頑固性透析中低血壓，該如何改善？

產生 analysis_refractory_idh_treatment_plan，交叉比對 8 篇文獻，提出 5 項治療策略及鈣的兩難整合方案。同步輸出 PDF 至 /Users/ccli/Documents/病歷/wiki_treatment_analysis.pdf。

## [2026-05-11] update | 新增 2 個 concept + 重構 hemodynamic_changes

從「低血鈣症」角度補強現有 wiki（曾短暫嘗試獨立 wiki_hypocalcemia/，發現與本 wiki 機轉內容重疊嚴重，改為合併）。

新增 concept：
- `concept_hypocalcemia_cardiac_effects` — 心肌收縮力依賴鈣的機轉、揭露潛伏性心衰竭、與血管路徑的臨床區辨表
- `concept_perioperative_calcium_management` — ionized vs total Ca、dialysate Ca 策略、輸注劑量、HBS 時序、術前準備

重構 `concept_post_ptx_hemodynamic_changes`：
- 機轉假說段改為顯式「雙路徑模型」（路徑 1：細胞外鈣下降；路徑 2：PTH 訊號撤除——後者解釋為何鈣補回血壓仍持續低）
- 三個 reset 假說從機轉段獨立出來
- 新增 RAAS 抑制 + McCarron 悖論 + 治療對策表
- 心肌路徑改為短段 + cross-link 到新的 hypocalcemia_cardiac_effects

## [2026-05-11] lint | wiki 健康檢查 — 17 頁、2 處不對稱修復

掃描 17 個頁面建立連結圖。檢查結果：
- ✅ 無 orphan page（每頁皆有 inbound link）
- ✅ 無 broken link
- ✅ 無內部矛盾陳述（dialysate Ca 1.75 mmol/L 用於圍術期 HBS vs 慢性 adynamic bone 場景避免——是情境分流不是矛盾）
- ✅ 無強制需新增的概念專頁

修復：2 處不對稱的 concept-concept 連結
- `concept_pth_cardiovascular_effects` 加上 → `concept_hypocalcemia_cardiac_effects`
- `concept_baroreflex_sensitivity_ckd` 加上 → `concept_perioperative_calcium_management`

未自動修復的觀察（需內容改寫，僅報告）：
- `analysis_refractory_idh_treatment_plan` 未引用 Shih 2013、Sofronie 2018、Pizzarelli 1993，但這 3 篇與「post-PTX IDH 治療」高度相關。分析寫作時聚焦於 iPTH 過度抑制 + BRS 框架，刻意未涉及這 3 篇的觀點（PTX 整體上減少 IDH、BP 改善 meta-analysis、長期 BP 趨勢）。未來若擴充分析可考慮納入。

## [2026-05-11] query | CAD 對 PTX 後頑固性 IDH 的貢獻

Query: 同一位 48 歲男性 ADPKD 透析 11 年、PTX 後 iPTH 過度抑制（17.5）、頑固性 IDH，新增資訊 RCA 完全阻塞 + LCX 於 2023/03 安裝支架——心血管疾病是否是 IDH 的原因？如何改善？

產生 `analysis_cad_contribution_to_refractory_idh`，定位 CAD 為「慢性 substrate」、PTH 過度抑制為「acute trigger」的協同模型。改善策略涵蓋冠脈評估、cardiac-protective HD（UF rate < 10-13 mL/kg/h、cool dialysate、HDF）、β-blocker 優化（cardioselective 最低劑量取代 carvedilol）、乾體重保守設定、Shih 2013 補進引用。引用 8 篇 src，與既有 `analysis_refractory_idh_treatment_plan` 互補（後者血管軸，本篇心臟軸）。

## [2026-05-11] query | 藥物盤點識別醫源性 IDH 加重因子

Query: 同一位 48 歲 ADPKD HD 病人完整藥單——保栓通 75 + 伯基 100 + 冠脂妥 10 + 沛暢 75，有沒有可調整的醫源性 IDH 加重因子？

確認沛暢 = Peysan = Dipyridamole（透過 CTH 仿單頁面）。產生 `analysis_iatrogenic_factors_in_refractory_idh`，識別 Dipyridamole 為最大可調整因子：PDE 抑制 → cAMP 累積 → 血管擴張，且 adenosine 重吸收抑制再強化擴張作用。在 PTX 後 PTH 撤除已造成血管路徑 2 失能的情境下，cAMP-elevating drug 是雪上加霜。

構成三軸框架：血管軸（既有）+ 心臟軸（既有）+ 藥物軸（本篇）。本軸介入成本最低、effect 最快，建議從這軸先試（停或減 dipyridamole 1-2 週評估 IDH 改善）。

註記：缺少 β-blocker 與 ACE/ARB 的觀察可能反映「已試過但因 IDH 停掉」——若如此，停 dipyridamole 比停 β-blocker 更該被優先考慮。

## [2026-05-11] update | 全面修訂三份 analysis — 整合病人個人醫療摘要 PDF（13 頁）

來源：病人提供 `/Users/ccli/Documents/病歷/個人醫療摘要.pdf` (整理日期 2026/05)。含心超 2026/04、核醫 2025/08、腦部 MRI/MRA 2023/12、腹部 MRI 2025/12、抽血 2026/04 完整數據與已嘗試介入清單。

**關鍵發現修正既有 analysis：**

1. **心臟病理被誤判**：先前推論 cardiac reserve 受限。實際心超 EF 73.7%（hyperdynamic）+ E/A 0.62（impaired LV relaxation）= **HFpEF physiology**。preload-sensitive 而非 contractility-limited。
2. **CAD 是 active progressing 而非穩定**：核醫 SSS=16、ΔTPD=16% severe reversible ischemia，**缺血擴及 LAD/LCX territory** 不只 RCA 區。
3. **腦部 MRI/MRA 2023/12 顱內動脈瘤陰性**：Dipyridamole 的中風二次預防 indication 已被影像排除——停藥論證更扎實。
4. **大量 cardiac-protective HD 介入已做**：停降壓藥、乾體重 +10 kg、Midodrine、HDF 1/週、4.5 hr、36°C 都已執行。剩 35.5°C、HDF 頻率、客觀乾體重。
5. **K 6.0 上升 + 缺鐵性貧血**：兩個既有 analysis 都漏掉的 modifiable factor。

**全面修訂：**

- `analysis_cad_contribution_to_refractory_idh.md`：心臟框架從「cardiac reserve」改為「HFpEF + active progressive CAD」；更新核醫數據；β-blocker 從「共犯」改為「在 HFpEF + ischemia 雙重 indication 下應重啟」；reality check 已完成介入；加上 transplant 評估作為 organizing principle；補上 anemia、K、AVG access 三個新觀察。
- `analysis_iatrogenic_factors_in_refractory_idh.md`：加 MRI/MRA 陰性段（dipyridamole indication 進一步薄弱）；新增藥物 reconciliation 警示（病人摘要的目前用藥未確認 4 藥）；新增 BB 重啟建議；新增 K 6.0 修飾因子。
- `analysis_refractory_idh_treatment_plan.md`：標註已完成介入 ✅；新增 K 與 anemia 修飾因子段；加結尾三軸整合段；補相關頁面連結。

無 analysis 被刪除——三軸（血管/PTH、心臟/CAD、藥物/iatrogenic）各自獨立未重疊。

## [2026-05-12] update | 補上佳立鈣劑量資訊 + ferric citrate switch 建議

病人補充：**佳立鈣錠 500 mg × 6/日 = 1,200 mg elemental Ca/日**（鈣型 phosphate binder）。

關鍵分析：
- KDIGO 上限警戒（< 1,500 mg/日）：1,200 mg 在上限
- 磷已控制良好（P=4.6）→ 不需這麼強的 binder
- adynamic bone 強烈懷疑（iPTH 17.5 + ALP 61）→ 多餘鈣跑去血管 / 軟組織
- 腹部 MRI 證實主動脈 + 冠脈鈣化 → 直接加重
- 合併缺鐵性貧血（MCV 69.2、RDW 19.3）

→ **理想對策：換成 ferric citrate（鐵爾思 / Auryxia）**——一石二鳥：減少 Ca load + 提供腸吸收鐵改善貧血。

三份 analysis 補入：
- `analysis_iatrogenic_factors`：藥物表加入佳立鈣 + Midodrine（之前漏列）；新增 §8 鈣 binder 換 ferric citrate 完整論述（含三個替代選項比較）；結論段升級為「第一級 dipyridamole + 第二級 ferric citrate switch」雙層
- `analysis_refractory_idh_treatment_plan`：病人摘要段加入 1,200 mg Ca/日 + 主動脈/冠脈鈣化；治療策略 §1 「減少碳酸鈣劑量」具體化為「換 ferric citrate」；鈣的兩難段補上 ferric citrate 是清晰一步
- `analysis_cad_contribution`：anemia 段把 IV iron 改為「首選 ferric citrate switch」；結論加入第 6 點 ferric citrate 三合一解方

## [2026-05-12] update | 補上透析液 Ca 3.0 mEq/L + Ca 收支總帳 + sequencing 邏輯

病人補充：**透析液 Ca = 3.0 mEq/L（= 1.5 mmol/L，中等濃度，IDH 保護偏好設定）**。

每日 Ca 收支算出：
- 佳立鈣 binder：~1,200 mg elemental Ca/日
- 飲食：~400-800 mg/日
- 透析液淨流入（1.5 mmol/L vs ionized Ca ~1.1）：~65-170 mg/日 平均
- **總計 ~1,600-2,000 mg/日，遠超 KDIGO 1,500 mg/日上限**

關鍵 sequencing 邏輯：透析液 3.0 mEq/L 本身**不是錯**——IDH 保護偏好需要。問題是**疊加鈣型 binder 後總量過高**。正確順序：
1. 先換 binder（佳立鈣 → ferric citrate）：移除 1,200 mg/日 Ca 來源，**不影響 IDH**
2. Dialysate Ca 3.0 mEq/L 暫維持不動
3. 換 binder 後重新評估（追蹤 Ca、P、Hb 後再決定 dialysate 是否需要微調）

三份 analysis 補入：
- `analysis_iatrogenic_factors §8`：補上 Ca 收支表 + sequencing 表（先動 binder 不動 dialysate）
- `analysis_refractory_idh_treatment_plan`：病人摘要補透析液 3.0 mEq/L；鈣兩難段加 Ca 收支總帳表 + sequencing 結論
- `analysis_cad_contribution`：病人摘要補用藥 + 透析液 Ca；剩餘可動段把「透析液 Ca 2.5」改為「目前 3.0 暫維持，先動 binder」

## [2026-05-12] update | 補上乾體重 + UF rate + IDWG 數據與 volume axis 結論

病人補充：
- 乾體重 72.5 kg（兩年內已上調 10 kg）
- 最近 3 次脫水量 3.6 / 3.8 / 3.6 kg

算出：
- 平均 UF 量 3.67 L/次
- **UF rate = 11.2 mL/kg/hr（intermediate 區，理想 < 10）**
- IDWG = 3.67 / 72.5 = **5.06%（理想 < 4%）**

關鍵結論：volume axis 剩餘空間極小
- 乾體重已從 62.5 → 72.5 兩年加 10 kg、IDH 仍頑固 → volume 不是主軸
- UF rate 11.2 雖在 intermediate 邊緣偏高，但接近理想 < 10
- 可動的選項：減 IDWG（5% → 4%）、延長 HD 時間 +30 min、HDF 提頻、加 4 次/週 HD
- 主軸還是 vascular tone (PTH) + cardiac (HFpEF/CAD) + 醫源性 (dipyridamole)

兩份 analysis 補入：
- `analysis_cad_contribution`：病人摘要補乾體重/脫水/UF rate/IDWG；透析處方段加 UF rate 改善表 + 弔詭觀察（volume 不是主軸）
- `analysis_refractory_idh_treatment_plan`：病人摘要補同上；§5 透析處方微調段補 UF rate 表 + 弔詭觀察

## [2026-05-13] query | PTX 前後乾體重耐受差異分析

Query: 為什麼 PTX 前乾體重可以調到那麼低？術後兩年半已調高 10 公斤仍低血壓，CTR 僅 0.4。

新增臨床追蹤數據（DW+10kg、CTR 0.4），交叉比對 6 篇文獻。結論：排除心因性與單純容量不足，確認問題為 iPTH 17.5 導致的血管阻力不足（low SVR）。與 Leiba 2013 Case I 高度吻合。治療策略修正：不再上調乾體重，最高優先讓 iPTH 回升。

## [2026-05-13] consolidate | 四份 analysis 整併為三份

原有 4 份 analysis 存在大量重複（病人摘要 ×3、ferric citrate ×3、K/anemia ×3、三軸總結 ×3）。

整併：
- `analysis_pre_ptx_dry_weight_tolerance` **刪除**，獨特內容（CTR 0.4 排除心因性 + 術前三機轉對比 + Leiba Case I 對照表）併入 `analysis_refractory_idh_treatment_plan` 問題定位段
- `analysis_refractory_idh_treatment_plan`（#1 血管軸）：保留為 master，新增 CTR/DW 段，K/anemia 精簡為 cross-link → #2，ferric citrate 精簡為 cross-link → #3，Ca 收支精簡為 cross-link → #3
- `analysis_cad_contribution`（#2 心臟軸）：病人摘要精簡為心臟特有數據 + cross-link → #1，UF rate 表精簡為 cross-link → #1，三軸總結移除
- `analysis_iatrogenic_factors`（#3 藥物軸）：ferric citrate §8 保留為 authoritative，三軸總結移除

結果：19 頁（-1），三份 analysis 各有清晰焦點，重複內容統一歸屬。

## [2026-05-14] update | Dipyridamole 對 AVG 保護的 RCT 證據

Query: 停沛暢以改善 IDH，但沛暢是否對人工血管（AVG）有保護作用？

在 `analysis_iatrogenic_factors` 新增 AVG patency 段落。DAC Trial（Dixon 2009, AJKD）為最大型 RCT，結果陰性——dipyridamole + aspirin 未顯著改善 AVG primary unassisted patency。AVG 反覆狹窄主因為新生內膜增生非血栓，DAPT 已提供足夠抗血小板覆蓋。停沛暢不增加 AVG 風險，反而可能透過改善 IDH 間接保護 AVG。

## [2026-05-14] update | ADPKD 保留 EPO 分泌 + ferric citrate 五重效益 + PRA 穩定

病人補充：目前不用 EPO 也不輸血，Hb 12.3 自維持。ADPKD 囊腫壁細胞仍能分泌 EPO（ADPKD 特殊優勢）。三份 analysis 更新：
- `analysis_prognosis_without_transplant`：有利因子新增 ADPKD 保留 EPO 分泌；免疫段補入 PRA 不會繼續升高的保護意義
- `analysis_cad_contribution`：貧血段加入 EPO 獨立、補鐵預期效果更好、不輸血保護 PRA
- `analysis_iatrogenic_factors`：ferric citrate 從三重效益升級為五重效益（新增 IDH tolerance + 保護移植 PRA）

## [2026-05-14] update | 移植三道關卡完整框架（心臟 + 免疫 + 解剖）

在 `analysis_prognosis_without_transplant` 補入 ADPKD 巨腎解剖障礙段：原生腎佔據腹腔空間→移植腎放置困難、三種切除時機比較（移植前/同時/移植後）、TKV 評估建議。移植關卡表從兩道擴充為三道（心臟 SSS=16 + 免疫 PRA 44% + 解剖 ADPKD 巨腎）。

## [2026-05-14] update | FlowPRA 移植免疫數據補入預後分析

來源：健康存摺截圖（115/03/02 移植門診抽血）。FlowPRA Class I 44%（MFI 563）、Class II 11%（MFI 355）。在 `analysis_prognosis_without_transplant` 新增移植免疫障礙段：中度致敏（Class I 44%）為配對障礙，但 MFI 偏低是緩衝。移植有兩道關卡（心臟 SSS=16 + 免疫 PRA 44%），均需主動處理。對策含 SAB 細分、acceptable mismatch、desensitization、活體評估、減少未來致敏。風險分層表新增 PRA 44% 為不利因子。

## [2026-05-14] update | HFpEF 治療策略完整段落補入 CAD analysis

在 `analysis_cad_contribution_to_refractory_idh` 新增「HFpEF 的治療策略——搬開壓在上面的四座山」段。涵蓋：已完成介入盤點（5 項 ✅）、剩餘 5 層優先序（CAD 處理 → BB → 透析微調 → iPTH 回升 → 貧血糾正）、禁忌清單、現實期望框架（四因子疊加 → 目標剩 HFpEF 本身）。核心訊息：HFpEF 無特效藥，策略是移除加重因子。

## [2026-05-14] update | 病人自我管理建議（工作安全、猝死預警、飲食、運動）

在 `analysis_prognosis_without_transplant` 新增病人自我管理建議段。涵蓋：工作安全（透析隔天為最脆弱時段、緊急聯絡卡）、心臟猝死預警症狀辨識、K 6.0 飲食管理（楊桃禁忌、高鉀水果、低鈉鹽陷阱）、運動建議（Petraki 2008 透析中運動改善 BRS +23%）、推動心臟科再評估為最重要單一行動。

## [2026-05-14] update | Bisoprolol 處方建議補入 CAD analysis

在 `analysis_cad_contribution_to_refractory_idh` β-blocker 段新增具體處方建議：Concor（康肯）1.25 mg QD 起步、非透析日開始、滴定至 5 mg 目標。說明 bisoprolol 選擇理由（高 β1 選擇性、無 α-block、有 1.25 mg 最小劑型）與應避免的 BB（carvedilol、propranolol、labetalol）。

## [2026-05-14] query | 無移植情境下的預後推估

Query: 綜合所有臨床資料，假設無腎臟移植，能否預測這位病人的壽命？

新增 `analysis_prognosis_without_transplant`。基線 48 歲 HD 中位存活 5-7 年，但 SSS=16 嚴重可逆缺血為最大單一威脅（年心臟事件率 10-15%）。三情境推估：不處理 3-5 年、處理可調因子但不處理 CAD 5-7 年、積極處理 CAD + 可調因子 7-10+ 年。有利因子包括年輕、ADPKD 病因（優於 DM）、Alb 4.2、EF 73.7%、仍正常上班。核心訊息：可調空間不小，但 SSS=16 的時間窗口有限。

## [2026-05-15] update | Dipyridamole indication 確認 = AVG 保護 → reframe 為 N=1 trial-off + Aggrenox ER upgrade option

病人補充：**醫師回覆當初開沛暢是為了保護人工血管（AVG）**——確認了 5/14 上游已預先推測的 AVG 保護 indication。

整合兩個視角（rebased onto 5/14 upstream）：

| 來源 | 主要論點 |
|------|---------|
| 5/14 上游 | DAC trial 結果 marginal、AVG 狹窄機轉是 neointimal hyperplasia 而非血栓、低 BP 反而是 AVG 血栓風險（停藥可能間接保護 AVG）|
| 本次補充 | DAC trial 用 Aggrenox ER 200/25 mg BID，病人是沛暢 75 mg IR — formulation 不一致；N=1 trial-off 8 週 + access flow 監測 decision tree；若需重啟建議升級到 Aggrenox ER 而非回到 IR |

合併後 §1-§5 重寫：
- §indication 場景 #5 AVG 保護描述補上 DAC trial 絕對數字（28% vs 23%, p=0.03）+ KDOQI Grade 2B
- 「RCT 證據其實 marginal」段保留上游 3 個論點（狹窄機轉、formulation 不一致、已有 DAPT）+ 反向思考（停藥可能保護 AVG）
- §2 新增 N=1 trial-off 8 週 + access flow 監測方案 + decision tree
- §3 替代方案首選改為 Aggrenox ER（升級 formulation）
- §4 β-blocker 段整合為「為何沒在用 + 是否該重啟」雙重評估
- §5-§7 編號精簡（移除重複的 BB 段）

教訓：「沒有 indication」的強斷論在 5/12 已被 5/14 上游修正，本次再被病人 ground truth 確認 → 維持「需 indication 確認 + 客觀 N=1 trial 測量 net effect」的開放態度比較穩健。

## [2026-05-15] update | 兩難不對稱框架 — sym vs asym dilemma 的決策邏輯區分

延續 dipyridamole 的問題：「停或不停都觸到 AVG，這算兩難嗎？」答：**算，但是不對稱兩難**。

`analysis_iatrogenic_factors` 新增「🧠 兩難不對稱框架」段，明確區分：

| 維度 | 鈣的兩難（symmetric）| 沛暢的兩難（asymmetric）|
|------|---------------------|-----------------------|
| 兩個方向 | 高 vs 低（反向）| 停 vs 繼續（同一變數開關）|
| 兩個 outcome 強度 | 相當 | 不對稱 |
| 可實測嗎 | 難（要看數年血管鈣化進展）| 可（8 週 access flow Doppler）|
| 有逃脫路徑 | 無（妥協中等）| 有（trial-off + Aggrenox ER 備案）|
| 決策邏輯 | 妥協中等 + 動其他維度 | trial-off + 監測 + decision tree |

雙箭頭分析：「繼續沛暢」= 弱正 + 中負（IDH 持續傷 AVG）；「停沛暢」= 弱負 + 中正（IDH 改善反保護 AVG）→ stop 的 EV 較高。

2×2 結果矩陣：stop 的兩格 = 最佳 + 中等且有救；continue 的兩格 = 現狀爛 + 全爆。

一般化教訓：遇到「停藥 vs 繼續」兩難先檢核三條件（箭頭對稱？可實測？有 fallback？）。三條件都滿足 → trial-off 是高 EV 低風險選擇而非賭注。

跨頁 cross-link：iatrogenic 新段連到 refractory_idh_treatment_plan 鈣兩難段做對比參照。

## [2026-05-15] lint | wiki 健康檢查 — 22 頁、1 orphan + 3 missing reciprocals 修復

掃描 22 頁建立連結圖。檢查結果：
- ✅ 無 broken link（22 頁所有 markdown link target 都存在）
- ✅ Concept ↔ Concept 連結全對稱
- ✅ 無內部矛盾陳述：β-blocker（HFpEF + ischemia 框架應重啟，舊「BB 是 IDH 共犯」已在 cad_contribution 明確標註為「原本框架...誤推論」）、dialysate Ca 3.0 mEq/L（全頁一致）、volume 不是主軸（全頁一致）、ferric citrate 框架（三/五重效益是不同 granularity 非矛盾）
- ✅ Analysis → Concept asymmetry 9 處皆設計如此（concept 是基礎知識，analysis 是個案應用）

修復：
- 🔴 **1 orphan**：`analysis_prognosis_without_transplant` 除 index/log 外無 inbound link → 在 3 份其他 analysis 的「相關頁面」段加上回連
  - `analysis_refractory_idh_treatment_plan` → 加 link + 說明「整合本軸介入對無移植情境下壽命的影響」
  - `analysis_cad_contribution_to_refractory_idh` → 加 link + 說明「CAD（SSS=16）為無移植情境最大單一壽命威脅」
  - `analysis_iatrogenic_factors_in_refractory_idh` → 加 link + 說明「Dipyridamole trial-off 等本軸介入是改善預後的低成本高效益槓桿」

之後狀態：22 頁，每頁皆有非 index/log 的 inbound link；無 orphan、無 broken link、無矛盾。

## [2026-05-19] update | Binder 選項三條 parallel 路徑 + 腎潔磷劑量換算 + LDL bonus framing

病人問「如果用腎潔磷 750 mg + 鐵劑」是否等同 ferric citrate。

關鍵反省：先前把 ferric citrate 標 🥇「首選」**過於武斷**——三條路徑（ferric citrate / sevelamer / lanthanum）對核心問題（移除 1,200 mg Ca/日）同樣有效，差別在於「鐵跟 binder 同藥 vs 分開」+「LDL bonus / 累積疑慮 / 給藥便利」。

對本病例個案推薦改為**腎潔磷（sevelamer）**，理由：
- LDL ↓ 5-10% 額外效益直接對應 [Q4 LDL 100 議題](analysis_cad_contribution_to_refractory_idh.md)（一石二鳥）
- 無 lanthanum 長期累積疑慮（病人年輕 48 歲、移植時程不定、可能還要透析多年）
- Sevelamer 是 polymer 結構、不被吸收、real-world 證據成熟

腎潔磷 750 mg 等效劑量換算：
- 現有 binding 需求：佳立鈣 3g/日 × 35 mg P/g ≈ 105 mg P/日
- Sevelamer 對等劑量：3.75 g/日 = 5 顆 750 mg/日（match 全 binding）
- **保守起步**：1 顆/餐 × 3 餐 = 3 顆/日 = 2.25 g/日（因 P=4.6 已控制良好）
- 漸進轉換 5 週時程（佳立鈣 6→4→2→0、腎潔磷漸加）

`analysis_iatrogenic_factors §7` 重大改寫：
- 移除 🥇「首選 ferric citrate」標籤、改為三條 parallel 路徑表
- 新增「decision-factor 對照」表（依 LDL / 簡化 / 缺鐵嚴重度 / 移植 outlook / GI 耐受個案化）
- 新增腎潔磷 750 mg 等效劑量換算 + 漸進轉換時程
- 新增鐵劑搭配表（口服 fumarate / liposomal / IV iron sucrose / IV isomaltoside）
- 新增藥物時機提醒（sevelamer 跟 levothyroxine、fluoroquinolone、鐵劑、mycophenolate 都要隔開）

同步更新 cross-link：
- `analysis_refractory_idh_treatment_plan` §1：「ferric citrate」→「非鈣型 binder（腎潔磷/ferric citrate/Fosrenol 三選一）」
- `analysis_cad_contribution`：3 處 ferric citrate 提及改為更中立的「非鈣型 binder」，標註腎潔磷的 LDL bonus 對應 Q4

教訓：跟「沒有 indication 就停藥」的強斷論一樣，把單一選項標為「首選」也是過早收斂。應該維持「多條 valid 路徑、依個案因素決定」的開放態度，把選項表 + decision factors 攤在病人/醫師面前。

## [2026-05-20] update | 實際臨床處置：沛暢 trial-off + Concor 1.25 mg QOD 啟動（2026/05/19 心臟科門診處方）

病人 2026/05/19 心臟科門診實際處方變動（本 entry 於 5/20 記錄）：
1. ✅ **沛暢（dipyridamole 75 mg）暫停**——進入 N=1 trial-off 8 週
2. ✅ **Concor（bisoprolol 1.25 mg）QOD 啟動**——服用日 = 二/四/六早上

服用日設計的合理性（透析 = M/W/F 晚上）：
- 透析時血藥濃度都很低（最近一次 Concor 距透析 36-60 hr → < 12% peak）→ 不加重 IDH
- 服藥日 2-4 hr peak 提供心肌保護 / 抗缺血 / diastolic filling time 延長
- 平均日劑量 0.54 mg（QD 的 43%）——極溫和

意義：三軸框架的「第一級可調整因子」+「第二級 BB 重啟」**同步啟動**，由心臟科主導執行。

對 IDH 改善歸因分析：兩個動作方向相反（停沛暢 → IDH 改善；加 BB → 可能輕微影響 IDH），任何 net 改善都可保守歸功於停沛暢。

更新 wiki：
- `analysis_iatrogenic_factors`：§1-§2 trial-off 從「建議」改「✅ 已啟動 2026/05/19」；§4 從「為何沒在用 + 是否該重啟」改為「已執行 + 服藥 schedule 表 + 滴定計畫 + 監測要點」；結論從「建議」改「✅ 已執行」
- `analysis_cad_contribution`：§HFpEF 治療策略第二項從「重啟 Bisoprolol」改為「✅ 已啟動 2026/05/19」；§Bisoprolol 處方建議新增「實際執行」並列表對照原建議 vs 實際處方（QD → QOD 更保守一階）；新增 QOD 比 QD 更安全的藥動學說明
- `analysis_refractory_idh_treatment_plan`：病人摘要補上實際處置

接下來預定追蹤：
- 每次透析 BP / HR / nadir 紀錄
- 服 Concor 當天清晨 BP / HR
- AVG bruit / thrill 每日
- 抽筋頻率
- 8 週後（2026/07/13）evaluate dipyridamole trial-off 是否要重啟（決策樹見 iatrogenic §2）
- 2-4 週後評估 Concor 是否上調至 QD（滴定 phase 2）
- **🔑 2026/07/29 預定重複核醫（cardiac SPECT）—— medical therapy 2 個月評估點**
  - 跟 2025/08 SSS=16、ΔTPD=16% 比較 → 決定是否推進到 CT angio / cath / RCA CTO PCI 評估
  - 醫師的策略邏輯：fair medical therapy trial → reassess → 依結果決定介入
  - 最可能的場景：SSS 改善但仍 ≥ 13 → 推動 cath / CT angio → RCA CTO PCI 進入排程

## [2026-05-20] update | 5/19 下肢動脈超音波（移植團隊 order）+ 年齡更新 49

病人從健康存摺發現 2026/05/19 早上 8:32（心臟科門診之前）的**下肢動脈超音波**報告——**移植團隊 pre-op vascular evaluation**，非症狀驅動。報告內容（病人無被醫師解釋，自行從健康存摺看到）：

| 項目 | 結果 |
|------|------|
| 主要發現 | 左 CFA（總股動脈）moderate stenosis |
| 整體判讀 | **無 > 50% 顯著狹窄** |
| 臨床症狀 | 病人無下肢 claudication / 冰冷 / 傷口 |
| 結尾 | "Please correlation with clinical status" |

**對移植準備的意涵**：解剖關卡的血管面**基本通過**——移植腎多接右側 external iliac，左 CFA 中度狹窄不影響首選位置；即使選左側，< 50% 也通常可接受。**主要剩下原生腎切除（ADPKD 巨腎）這個 sub-關卡**。

**對 IDH / 心臟治療影響**：直接影響極小；間接讓 DAPT 維持的論證更扎實（多一個 antiplatelet indication）。

**年齡更新**：48 → 49（2026/05 已過生日）。

`analysis_prognosis_without_transplant` 更新：
- 「移植兩道關卡」改為「**三道關卡**」並補上血管面 sub-status
- 「解剖障礙」段補入 2026/05/19 下肢動脈超音波獨立小段
- 補充：血管面 green light + 巨腎仍是主要 anatomic 障礙

`analysis_refractory_idh_treatment_plan`：病人摘要年齡標註更新（48 → 49）。

教訓：**台灣健康存摺的雙刃劍**——病人能即時看到所有檢驗 / 影像結果，但**沒有醫師解釋層**，容易產生焦慮（看到 "moderate stenosis" 時不知該怎麼想）。wiki 在這裡的功能就是當「自助式解讀層」，幫病人理解報告對個案的真實意涵（這份報告其實是好消息）。

## [2026-05-20] update | 4 次住院病歷時間軸 + 三個重大發現

從健康存摺下載 89 張住院病歷截圖（IMG_0923-1013）放 `raw/hospitalization/`（已 .gitignore 不上 GitHub）。Tesseract OCR (chi_tra+eng) 批次萃取後識別出 4 次住院邊界：

| # | 日期 | 醫院 | 主診斷 | 主處置 | IMG 範圍 |
|---|------|------|--------|--------|---------|
| 1 | 2019/10/15-24 | NTUH | ADPKD 右腎囊腫出血 + PD→HD | 右腎 TAE + Permcath | 0923-0956 |
| 2 | 2019/12/04-09 | NTUH | ADPKD 左腎囊腫出血 | 左腎 TAE | 0957-0977 |
| 3 | 2023/03/10 | **東元綜合醫院**（新竹）| CAD triple vessel | LCX PCI + DES | 0978-0984 |
| 4 | 2023/10/11-16 | NTUH | Secondary HPT | Subtotal PTX + autoimplant | 0985-1013 |

**三個重大發現：**

1. **🔥 Ezetrol 被不明原因停藥**：2023/10 PTX 前用藥含 Crestor 10 + **Ezetrol**（雙重 LDL 控制）；目前無 Ezetrol。對應 5/19 Q4「LDL 100 太高」議題——**先加回 Ezetrol 10 mg 可能直接拉下 25-30 mg/dL**，比上調 Crestor 更高效率、副作用更少。
2. **CAD triple vessel 在 2023/03 心導管就確認**：之前 wiki 寫「核醫 2025/08 才發現缺血擴及 LAD/LCX」不正確——校正為「2023/03 心導管已知 triple vessel，2025/08 核醫證實 LAD/LCX 持續缺血」。RCA CTO 議題拖了 3 年未處理。
3. **兩院系統議題**：心臟科在東元、移植/PTX/一般追蹤在 NTUH。可能造成 medication reconciliation 漏失（Ezetrol 停藥可能就是這原因）。

**其他校正：**
- HD 11 年 → 實為 PD 4.5 年（2015-2019）+ HD 6.5 年（2019-2026），合計 11 年透析
- 移植 waiting list 從 2015 開始（已 11 年）
- PTX 前 BW 65.9 kg、BP 158/99（明顯 HTN）→ PTX 後乾體重 +10 kg、BP 80-90 的對照基準

新增頁面：`analysis_hospitalization_timeline.md`（cross-link 到三軸 + prognosis 4 個既有 analysis）。

實作細節：
- Tesseract chi_tra+eng OCR via subprocess（pytesseract 在這版 Python 有 UnicodeDecodeError），89 張 ~3 min 完成
- OCR text 暫存 /tmp/hospitalization_ocr/（含病歷號等 PII，不會 commit）
- raw/hospitalization/ 與 .gitignore 同步 commit

## [2026-05-20] update | TKV 軌跡：3,407 → 1,048 mL（−69%）— 解剖關卡重新評估

Query: 2019 TAE 前雙腎大小？

從 IMG_0941-0943 找到 2019/10/15 MRI 報告（TAE 前）：
- **TKV 3,407 mL**（Grade IV, 75-100% 侵犯）
- 部分囊腫 hemorrhage
- 報告只給合計 TKV，沒拆分左 / 右腎個別體積
- TAE 程序報告（IMG_0944-0946）聚焦血管定位 + coils，無腎臟尺寸

對比 2025/12 個人醫療摘要 p.6 的 TKV 1,048 mL：
- **減少 −2,359 mL（−69.2%）**
- TAE 策略極為成功

對移植解剖關卡的重大校正：
- 2019 的 3,407 mL：幾乎一定要原生腎切除才能移植
- 2025 的 1,048 mL：落在「邊緣值」（1,000-1,500 mL）→ **可能不需切除原生腎**

更新：
- `analysis_hospitalization_timeline §1`：新增 TKV 軌跡表 + 閾值對照 + MRI 報告局限說明
- `analysis_prognosis_without_transplant 解剖關卡 sub-section`：升級為「ADPKD 巨腎 — TAE 後其實已大幅改善」+ 三道關卡 table row 反映 TKV 改善
- 整體框架：解剖關卡從「需處理巨腎」轉為「血管 + 巨腎兩個 sub-面向都接近 green light」

待行：未來如能跟移植團隊確認「TKV 1,048 是否需切原生腎」，再進一步收斂預後評估。用戶決定暫時不問，因為還沒排到 active waitlist call-up。

## [2026-05-20] consolidate | analysis_master_timeline.md — 統整 5 份 analysis 的完整時間軸

User query：「請仔細看這五個 pages，然後統整出一個新的 wiki：把各種重要事件，包含手術、檢查、用藥的時間軸列出來」。

新增 `analysis_master_timeline.md` 作為 wiki 中央 hub，從 5 份既有 analysis 萃取所有 dated events：

**結構**：
- 病人 baseline（年齡、診斷、透析年資、移植 waiting 時長）
- 🗓 **Master Timeline 大表**（1978 → 2026/07/29 預定，時序排列，類別欄）
- 🔪 手術 / 介入處置 5 次累積表
- 🩻 重大影像檢查表
- 🩸 抽血數值演變（最新 + 關鍵歷史 baseline）
- 💊 用藥沿革（PTX 前 vs 目前 vs 預期未來）
- 🎯 三道移植關卡 status
- 📚 跟 5 個既存 analysis 的 cross-link 對照表
- **五句話交給新醫師版本**（任何科別第一次見你都能用）

**雙向 cross-link**：5 個既有 analysis 的「相關頁面」段都加上 master_timeline 連結（🗓 emoji 標識）。

**設計理念**：
- 既有 5 個 analysis 各自深入特定軸（血管/心臟/藥物/預後/住院）
- 但跨頁瀏覽時序時，讀者需要在 5 個 tab 之間跳——成本高
- master_timeline 提供「**首先讀這個 → 想深入哪個面向再 click 去**」的進入點
- 五句話框架幫病人在任何新門診快速 onboarding 新醫師

更新 index.md（加 master_timeline 條目，🗓 prefix 標識）+ log（本 entry）。

Wiki 規模：5 analyses → **6 analyses**；雙向 cross-link 全面、master 為 hub。

## [2026-05-20] lint | wiki 健康檢查 — 24 頁、3 處 stale claims 修復

掃描 24 頁建立連結圖。健康狀況：
- ✅ 無 broken link
- ✅ 無 orphan page
- ✅ Concept-Concept + Analysis-Analysis 連結全對稱（master_timeline 整合後保持平衡）

修復：3 處 5/19 處置後未更新的 stale claims
- `analysis_refractory_idh_treatment_plan` 病人摘要：「血液透析 11 年」校正為「透析 11 年（PD 4.5 年 + HD 6.5 年）」
- `analysis_refractory_idh_treatment_plan` 結論段：「Dipyridamole 若仍在用 → 停藥候選」改為「✅ 已 trial-off 啟動 2026/05/19；7/13 evaluate」
- `analysis_iatrogenic_factors` 藥單觀察段：「沒有 β-blocker」加註 5/19 狀態更新（Concor 已啟動）

未自動修：
- Question YAML 中 4 處「48 歲」（歷史 query framing，audit trail 意義）
- `analysis_prognosis` 中 "HD 11 年"（generic 描述、不影響推論）

教訓：**wiki 動態演化的「副本」效應**——5/19 心臟科處置這種重大變化會影響 wiki 多處，本次 lint 抓到 3 處需要更新。建議**每次重大臨床變化後加做一次 mini-lint**（grep 變化的關鍵字，譬如 "沛暢"、"β-blocker"、"目前用藥"，看看哪些 analysis 受影響）。

## [2026-06-05] update | 6/4 月度抽血（松禾診所）+ 三院系統校正 + 三大正向發現

病人提供 2026/06/04 健康存摺月度抽血截圖（松禾診所 order）+ 2026/05/07、05/09 補測。確認：
- **新增第三家醫療機構：樹林松禾診所**（透析 M/W/F + 月度抽血 + 用藥微調）
- 之前 wiki 寫「兩院系統」校正為「**三院系統**」（NTUH + 東元 + 松禾）

**三大正向發現：**

1. 🔥 **iPTH 17.5 → 28.6（+63%）— wiki §1「讓 iPTH 回升」目標正在執行中**
   - 病人補充：松禾診所醫師 ~2026/05/04 建議停活性維生素 D
   - 結果：4 週後 iPTH 開始回升，符合典型生理時序
   - 同步呼應：Ca 9.0 → 8.5（鈣回到骨頭）、P 4.6 → 5.6（骨釋放）、ALP 61 → 69（骨活化）
   - 框架校正：「adynamic bone 強烈懷疑」**鬆動**；不需要 teriparatide
   - 警示：Ca 持續下降需監測（目前 corrected Ca 8.66 仍在 normal）

2. ✅ **K 6.0 → 5.4 → 5.0 — 已正常**
   - 從「需處理 modifiable factor」降為「正常 follow-up」
   - 無需 Lokelma / Patiromer

3. 🔥 **缺鐵性貧血明確化（新測 ferritin + iron + TIBC）**
   - Ferritin 35.3、TSAT 7.0%（20/287）→ 明確功能性缺鐵
   - Hb 12.3 → 11.2（−1.1）—— 已影響造血
   - Platelet 505 → 747 —— 缺鐵反應性血小板增多
   - 補鐵從「建議」升級為**「必做」**

**6 份 analysis 同步更新：**
- `master_timeline`：lab 表整體 update 為 6/4 對照；新增松禾診所到三院系統表；新增 vit D 停藥 + 6/4 lab 兩個時間軸事件
- `refractory_idh_treatment_plan`：病人摘要更新；§1「讓 iPTH 回升」改為「✅ 已在執行中」+ Ca 下降監測警示 + 不需 teriparatide
- `iatrogenic_factors`：藥單 reconciliation 段升級為三院；§6 K 改為「已正常」；§7 缺鐵明確化為「必做」
- `cad_contribution`：anemia 段補入 ferritin/TSAT 確認
- `prognosis_without_transplant`：「介入尚未執行」改為「已啟動 + iPTH 證實有效」

**新議題**（待下次門診帶到）：
- 確認 Ezetrol 停藥時點 / 原因（三院 reconciliation 失誤可能源）
- 換 binder 時程（P 5.6 上升中、不能急減；ferric citrate 為首選，同步補鐵）
- Triglyceride 222 高（待 LDL 完整 panel 一併處理 Q4）

## [2026-06-05] correction | 三院系統校正為兩院 + Concor trial 失敗（6/4 停藥）

病人補充三項關鍵校正：

1. **東元只是 2023/03 LCX PCI 單次事件**——之後因東元無法處理 RCA CTO，心臟追蹤全轉 NTUH。從未回診過。Plavix 處方源是 NTUH 不是東元。
2. **5/19 心臟科門診是 NTUH 心內**（不是東元）。Concor + 停沛暢處方來自 NTUH。
3. **🔥 Concor 1.25 mg QOD 已於 2026/06/04 暫停**（IDH 變嚴重，trial 僅 16 天）。

**框架校正**：
- 三院系統 → **兩院系統**（NTUH + 松禾）；東元歸類為歷史一次性事件
- Ezetrol 停藥之謎不再是「跨院 reconciliation 失誤」，而是「NTUH 內部 med simplification 之謎」
- BB 不再是「已啟動進行中」，而是「**trial 失敗**」狀態

**Concor trial 失敗的歸因分析（多因素疊加假說）**：

5/19 → 6/4 期間病人經歷多項變動，單獨歸罪 Concor 可能過度簡化：

| 因子 | 對 IDH 加重的方向 | 強度 |
|------|----------------|------|
| Concor 1.25 mg QOD | 輕度（HR 反射代償減弱）| 弱-中 |
| **vit D 停 → Ca 9.0 → 8.5** | **加重**（concept_hypocalcemia_cardiac_effects：Shinoda 1992 Ca 7.8 即可誘發）| 中 |
| Hb 12.3 → 11.2（缺鐵惡化）| 加重（氧供應↓）| 中 |
| 停沛暢 | 應改善但效果不夠抵銷 | 中 |

→ wiki framework **預測到了這個 trade-off**——iPTH 回升路徑會有 Ca 下降的副作用，會跟 cardiac axis 互動。**這不是 framework 失敗，是 framework 提前看到的「軸間互動」**。

**未來 BB 重新挑戰的條件**（推薦選項 D）：
- 先把 Hb 拉到 13（補鐵 / ferric citrate switch）
- Ca 穩定 > 8.8（加部分 Ca 補充 or vit D 微量重啟）
- iPTH 在合理範圍（avoid further bone steal）
- 然後再 retry BB

**6 份 analysis 同步更新：**
- `master_timeline`：三院 → 兩院；東元歷史事件框；5/19 改為 NTUH；新增 6/4 Concor 停藥事件；用藥表中 Concor 改 strikethrough + 失敗 trial 標註
- `iatrogenic_factors`：三院段改為兩院；§4 BB 從「✅ 已執行」改為「❌ trial 失敗」+ 多因素疊加分析 + 未來 4 個選項
- `cad_contribution`：HFpEF 治療策略第二項改為「BB trial 失敗」+ 暫不再挑戰；Bisoprolol 處方段加上 trial timeline 與失敗註記
- `refractory_idh_treatment_plan`：病人摘要補 5/19 處方 + 6/4 停藥
- `prognosis_without_transplant`：核心訊息段補 BB trial 失敗
- `log`（本 entry）

**教訓**：
- 多軸介入的時間軸要錯開——同時動 dipyridamole + BB + vit D 三個變數，IDH 惡化時難歸因
- wiki 的 concept 層（hypocalcemia_cardiac_effects）成功預測了 trade-off，但 framework 仍要叮嚀「**分批做、不要同時動**」
- 病人的 medication reconciliation 還有 history 細節需要持續校正（東元只一次、Plavix 來自 NTUH 等）

## [2026-06-05] query | 體重時序軌跡 + CTR/BMI 三指標互補解讀

Query: 把各時期的體重列出來。

從 OCR + wiki + 個人醫療摘要撈出 6 個明確時點 + 1 推算：92.2 → 81.55 → 69 → 65.9 → ~62.5 → 74 → 72.5 kg（時序跨 2019-2026）。

User follow-up：「CTR 0.4 那這樣乾體重有偏高嗎」——指出我口頭評論「BMI 25.7 過重邊緣」框錯。

**重要校正：CTR vs BMI vs BW 量的不是同一件事**
- CTR 量水（容量負荷）→ 你 0.4 = 無容量過載
- BMI 量整體質量 vs 身高
- BW 量總質量

→ 三個指標同時看：CTR 0.4 + BW 72.5 = 體重是真實質量、不是水腫的假體重。

**透析病人 BMI 是 reversed**：
- 一般人 BMI 25-30 = 過重
- HD 病人 BMI 25-30 = **存活率最好區**（obesity paradox）
- 你 25.7 在 sweet spot

**校正前 vs 校正後 framing**：
- 前：「乾體重被設定偏高為了撐 IDH」（隱含 volume 跟 IDH 相關）
- 後：「乾體重 72.5 kg 是真實質量、CTR 0.4 確認無容量過載、BMI 在 HD 是存活最佳區」

→ 呼應 [analysis_cad_contribution 弔詭觀察](analysis_cad_contribution_to_refractory_idh.md)：volume 已排除為主軸；IDH 主因是 vascular tone + cardiac + iatrogenic。

**新增 master_timeline 整段 sub-section「⚖️ 體重 + CTR + BMI 跨時序軌跡」**，含：
- 體重時序表（6 + 1 個時點）
- CTR + BMI + BW 三指標互補解讀
- HD 病人 BMI obesity paradox 表（BMI 25-30 存活最佳）
- 體重變化三段敘事（PD/HD 轉換、穩定 HD 期、PTX 後 IDH 戰場）
- 結論：72.5 kg @ CTR 0.4 = 健康設定、IDH 改善後不需再降乾體重

掃描 wiki 確認無「乾體重偏高」殘留 wrong framing。

## [2026-06-05] paradigm-shift | HD 病人 CAD 機轉跟一般人不同 — 全面 reframing

Query：「現在好像有個新的研究：洗腎病患的血管阻塞，大部分是因為鈣化或是鈣磷不平衡導致 → 對洗腎患者來說，降低 ldl 對於減少血管阻塞的效益相對比較小。你要不要查一下有沒有相關的論文？」

→ WebSearch 確認 user 完全正確。三大 RCT（4D 2005 / AURORA 2009 / SHARP 2011 HD subgroup）all negative，KDIGO 2013 不建議 HD 病人啟動 statin。**HD CAD 機轉是 Ca-P-driven medial calcification 為主、LDL-driven atherosclerosis 為次**。

**新增 concept_hd_cad_paradigm.md**（wiki 第 6 個 concept）：
- HD CAD vs 一般 CAD 機轉對照表
- 三大 RCT 詳細（4D Wanner / AURORA Fellström / SHARP Baigent）
- KDIGO 2013 lipid management 完整建議表
- Sevelamer 升級為「anti-vascular-calcification 戰略核心」（不只是 LDL bonus）
- 治療優先序全面重排
- 一般化原則：Ca-P 控制 > LDL 控制

**Q4 LDL framing 全面校正**：
- 之前：「LDL 100 對 CAD 高風險者偏高、加 Ezetrol 是 Q4 解法」
- 校正：「LDL 100 在 HD 是 acceptable、加 ezetimibe 在 HD subgroup 缺乏 RCT 支持、Q4 降級」
- → 5/19 心臟內科門診清單 PDF 雖然 Q4 排第四已是降級，但**現在改為「可問可不問」、不應該列為 must-ask**

**更新（4 個 file）**：
- `concept_hd_cad_paradigm.md`（新增）
- `analysis_cad_contribution`：剩餘可動段第 6 點 binder 升級為「anti-vascular-calcification 戰略核心」+ 新增第 7 點「LDL 不需嚴控」+ 相關頁面加 cross-link
- `analysis_iatrogenic_factors §7`：標題從「🔥 二級可調整因子」升為「🥇 anti-vascular-calcification 戰略核心」+ decision-factor 表 LDL 行降級+ 結論段優先序重排（binder 升 #1、dipyridamole 降 #2）+ 相關頁面加 cross-link
- `analysis_master_timeline`：lab 表加 LDL 100 = HD acceptable 註記 + cross-link concept_hd_cad_paradigm
- `index.md`：concepts 段加 concept_hd_cad_paradigm（🔥 prefix）+ header update（20 → 25 pages）

**教訓（meta）**：
- Wiki 之前過度套用一般 CAD framework 到 HD 病人——這是 paradigm 應用錯誤
- User 的提問揭露了 wiki 整體未整合的 paradigm shift（KDIGO 2013 已有 13 年，wiki 卻未充分內化）
- 應該定期 audit「wiki 是否套用了不適合 HD 的一般科 framework」
- WebSearch 證實 user 的直覺、補強了 wiki 的證據基礎

Wiki 規模：5 analyses + 6 concepts + 11 src + master + hospitalization timeline = 25 頁。

## [2026-06-05] correction | Binder 個案推薦 sevelamer → **ferric citrate**（鐵爾思）

User query：「sevelamer 是你說的含鐵的磷吸收劑嗎」

→ 揭露我前一輪 commit 推薦不一致：把 sevelamer 標為「戰略核心」首選、但 sevelamer **不含鐵**；含鐵的是 ferric citrate。

**雙重校正同時發生：**
1. 6/4 lab 確認缺鐵（TSAT 7.0%、Ferritin 35.3、Hb 11.2 ↓）→ 鐵補充從「建議」升為「必做」
2. HD CAD paradigm 確認 LDL bonus 不再是 priority → sevelamer 的優勢弱化

→ **rebalance 應該偏向 ferric citrate**：
- 直接攻擊 Ca-P 軸（HD CAD 主 driver）── sevelamer/ferric/lanthanum 三者等同
- 同時補腸吸收鐵 ── 直接解決 6/4 lab 缺鐵問題（一藥兩用）
- 減少未來輸血需求 → 保護 PRA 44% 不再升高 → 保護移植機會
- 簡化用藥（一顆 vs 兩顆）

**更新 3 個 file：**
- `concept_hd_cad_paradigm`：sevelamer 特殊位置段改為「非鈣型 binder 的特殊位置」（三者皆核心）+ 補上個案 decision-factor 表（強推 ferric citrate）+ 治療優先序表的 binder 推薦修正
- `analysis_iatrogenic_factors §7`：decision-factor 對照表全面 rebalance（缺鐵升為強 factor、LDL 弱化）+ 個案推薦從 sevelamer 改為 ferric citrate + 結論首選同步改
- `analysis_cad_contribution`：剩餘可動段第 6 點 binder 推薦補上 ferric citrate 為個案首選

**教訓**：
- 推薦不一致是因為 paradigm shift 中（HD CAD 框架升級時）只改了「升級理由」沒重新評估「個案首選」
- User 一個簡單事實問題（含鐵嗎）揭露了這個 inconsistency
- 維護 wiki 時：**每次有新 lab/paradigm 變動 → 重新跑 decision-factor 對照表**，不要假設前一輪結論還對

**校正前 vs 校正後**：
- 校正前：sevelamer 首選（LDL bonus，但忽略 user 6/4 缺鐵已明確）
- 校正後：**ferric citrate 首選**（同時解 Ca-P + 缺鐵 + 移植 PRA + 簡化用藥；sevelamer 為次選）

## [2026-06-05] correction | Binder 分類速查表（防止 sevelamer = 含鈣的誤解）

User query：「Sevelamer 本質上也是一個含鈣的磷結合劑」

→ 事實校正：sevelamer **不含鈣**——是合成 poly(allylamine) 交聯聚合物，完全不含金屬。它就是用來取代鈣型 binder 解決血管鈣化問題的解方。

User 的誤會是**外部來源**（不是 wiki 寫錯）——grep 確認 wiki 無「sevelamer 含鈣」描述。但 wiki 雖然多處說「sevelamer 是非鈣型」，**沒有一個地方明確 categorize 所有 binder 結構**，讀者要自己整合。

**新增「Binder 分類速查表」於 `analysis_iatrogenic_factors §7` 開頭**，5 列表清楚顯示：
- 鈣型 carbonate（佳立鈣）→ 加重鈣化
- 鈣型 acetate（鈣易善）→ 加重鈣化
- **非鈣型 polymer（sevelamer / 腎潔磷）→ 減緩鈣化**
- 非鈣型 鐵基（ferric citrate / 鐵爾思）→ 減緩鈣化 + 補鐵
- 非鈣型 稀土（lanthanum / 福斯耐爾）→ 減緩鈣化

並補上 sevelamer 結構解釋（人工聚合物、無金屬）+ 4 個關鍵 RCT（Treat-to-Goal、RIND、DCOR、INDEPENDENT-CKD）證實 sevelamer vs Ca-based binder 有減緩鈣化 / mortality benefit。

教訓：
- 把基本事實放在最前面（分類速查表）比假設讀者能整合多處描述安全
- User 的誤會也是個 reminder——名稱接近（sevelamer 聽起來像 "Ca-vel-amer"？）會造成混淆
- 未來新增 / 修訂 wiki 時，**對核心名詞要有「速查表」級的 entry point**，不要假設讀者讀完上下文就懂

## [2026-06-05] add | Plan A / Plan B binder 決策框架（fallback 思維）

User query：「如果採取 Fosrenol + 補鐵呢？」

→ 攤開兩個策略對照：
- Ferric citrate（一藥兩用、整合）vs Fosrenol + IV iron（強度組合）
- 兩者各有 valid 場景

新增「🎯 Plan A / Plan B 決策框架」於 `analysis_iatrogenic_factors §7`，內容：
- **Plan A**：Ferric citrate 試 1-3 個月（起步 1 顆/餐 × 3 + 漸進取代佳立鈣）
- **Plan A 評估點**：四個結果分流表（達標繼續 / 加 IV iron / 切 Plan B / 切 Plan B）
- **Plan B**：Fosrenol 750mg 嚼碎/餐 + IV iron sucrose 100mg × 5-10 次
- **Early triggers**：P > 6.0 連 2 月 / Hb < 10.5 / 嚴重 GI 不耐 / 7/29 核醫前想 Hb 快速改善
- **對話框架**給門診用（有 fallback 的試藥計畫醫師更易接受）

說明「為什麼預設 Plan B 而非 sevelamer」：Plan A 失敗通常代表沒解的問題是 P 結合力或 Hb 補正速度——這兩件事 Fosrenol + IV iron 都有比 sevelamer 更強的論點。Sevelamer 保留為「兩者都不耐受」的更後備。

教訓：對「結果要等 1-3 個月才見分曉」的介入，**預先設好 Plan B 比硬卡 Plan A 更務實**。把單藥決策變成「有 fallback 的試藥計畫」對病人與醫師都更友善。

## [2026-06-08] update | 2026/06/04 NTUH 腹部+骨盆腔 CT —— 首次 L/R 拆分、移植解剖綠燈升級

User 提供 10 張健康存摺 CT 報告截圖（IMG_1027-1036）。

**重要日期校正（agent 自己搞錯然後 user 糾正）**：
- 我一開始看「就醫日期/入院日期: 114/12/16」就以為 exam 是 12/16 → 錯
- User 指出去年 12 月只有做 MRI、6/4 才照 CT → user 對
- 健康存摺的「就醫日期」欄是**開單那次的門診日期**（不是真正做檢查那一天）
- 實際 CT exam date = **2026/06/04**（民國 115/06/04）；報告 6/6-6/7 上傳

→ 這實際上是個**升級的好消息**：MRI（2025/12 TKV 1,048）→ CT（2026/06/04 TKV 1,030）是**半年間隔 + 兩個獨立 modality 互證 TKV stable**，不只是同月 modality 噪訊。

**CT 內容（兩份報告，腹部 + 骨盆腔同日，無造影劑）**：
- 主動脈 + bifurcation + 冠脈鈣化（再次 confirm）
- 多囊肝 Grade II（25-50%），最大 cyst 2.6 cm at S5/6
- **多囊腎 Grade IV，TKV: R 427.7 + L 602.3 = 1,030 mL**
- Conclusion: **"TKV 1030 ml stable"**（無進展）
- 膀胱 atrophic change（11 年 anuric 預期表現）
- 無腹水（vs 2019/10 還有 small ascites → 改善）
- 無 lymphadenopathy / bony defect

**🔥 重大新發現：左右腎終於拆分**

| 部位 | 體積 | vs 正常單側（~150 mL）|
|------|------|--------------------|
| 右腎 | 427.7 mL | 2.9× |
| **左腎** | **602.3 mL** | **4.0×** |
| 差距 | 左大於右 174.6 mL（41%）| — |

→ 對移植解剖有具體意義：移植腎標準放入**右髂窩**，右側原生腎大小最關鍵；**你右側偏小**反而是 favorable，**強化「不需切原生腎」的論證**。

**TKV 半年 stable**（MRI 2025/12 → CT 2026/06/04，6 個月間隔）：TKV 合計 1,048 → 1,030 mL（−18 mL / −1.7%）→ 兩個 modality + 半年間隔同時取得近似結果 = **TKV 真的 stable 的強證據**（不只是測量噪訊）。

**4 個 file 同步更新**：
- `analysis_hospitalization_timeline §1`：TKV 軌跡表加 CT row + L/R 拆分；MRI 報告局限段改為「CT 有時拆分」
- `analysis_prognosis_without_transplant`：三道關卡 #3 解剖升級為 green light；TKV trajectory 表加 CT；surgical anatomy 段補入右側偏小的意義
- `analysis_master_timeline`：master timeline 新增 12/16 CT row；imaging table 加 CT；三道關卡 #3 升級
- `log`（本 entry）

**對未來門診的意涵**：
- 跟移植團隊談時可以強調「右側原生腎 < 500 mL、右髂窩有足夠空間」
- 不需額外做 volumetry（CT 已給出 L/R 拆分數據）
- "TKV stable" 確認 ADPKD 短期內無進展、移植窗口相對 stable

**Meta 教訓（給未來 agent）**：
- 健康存摺欄位「就醫日期/入院日期」是**開單那次的門診日期**、**不是**做檢查那天
- 真正的 exam date 通常是螢幕最上方的日期（影像上傳前的最近一次就醫）
- **agent 不能 override user 對自己時間軸的記憶**——user 說 12 月只做 MRI 就是只做 MRI
- 下次遇到健康存摺日期混淆，先問 user 確認，不要 unilaterally「校正」

## [2026-06-08] update | 為什麼移植腎放右髂窩 + 你個案的 6-factor fit

User query：再整理一下為什麼移植腎比較適合放在右邊？

之前 wiki 多處提「移植腎放右髂窩」但**沒展開解剖理由**——這是個常識但需要明確 documentation 給未來自己 / 醫師 / 家人看。

新增 sub-section 於 `analysis_prognosis_without_transplant` 的解剖障礙段，標題：**「🩻 為什麼移植腎放在右髂窩 + 你個案的 6-factor fit」**

內容結構：
1. **5 個一般解剖 / 手術原因**（髂血管解剖、大腸位置、輸尿管接合、外科姿勢、保留左側給二次移植）
2. **ADPKD 特殊考量（第 6 因子）**：同側原生腎大小決定空間，越小越好
3. **個案的 6 因子 fit 表**：全打勾，特別第 6 條（右腎 427.7 < 左腎 602.3）是 ⭐⭐⭐ favorable
4. **論證升級鏈**：TKV 1,030 邊緣值 → CT 拆分 → 右側 427.7 → 右髂窩有空間 → 不需切原生腎
5. **何時反向移植左側**：你 4 個反向 trigger 全沒有 → 不需要反向

對話框架（給移植團隊門診用）也寫進該段。

教訓：「常識」也需要 documentation——下次任何讀者想知道「為什麼右側」，wiki 直接答得出來。

## [2026-06-08] update | 足部血管狀態 + HD 病人足部自我照護 checklist

User query：「那腳部血管的狀況呢」——指出 wiki 沒專門整理過下肢遠端 / 足部血管，問現況。

**現況整理**（從現有資料 imply）：
- 5/19 下肢動脈超音波涵蓋髂、股、膕、脛動脈 → 無 > 50% 狹窄、無症狀
- **但足背 / 後脛遠端細節無 documented**
- CT 主動脈 / 冠脈鈣化 → 推測下肢中層鈣化全身性存在
- **大血管 OK + 無症狀 = 臨床 OK，但無遠端量化 documentation（如 ABI）**

**新增 2 個 sub-section**：

1. `analysis_prognosis_without_transplant 解剖障礙段` 加入 **「🦶 足部血管狀態 — 已知 OK 但 documentation 不完整」**：
   - 6 個部位狀態對照表（信心程度標註）
   - 結論：大血管 OK + 無症狀，但遠端無量化 documentation + 累積風險基底存在
   - HD 病人足部風險機轉表（5 項）
   - 特別點出 IDH 是「容易忽略的足部血流 stress test」
   - 下次門診可推進：ABI、衛教指導、症狀通報

2. `analysis_prognosis_without_transplant 自我管理建議` 新增 **「### 5. 🦶 足部每日自我檢查」**：
   - Daily checklist（7 項：皮膚、腳溫、趾色、足背動脈、後脛動脈、趾甲、趾縫）
   - 穿鞋習慣 4 條
   - 5 個立刻就醫的警訊（claudication、不癒合、急性紫黑、rest pain、發燒紅腫）
   - 原 #5「最重要的單一行動」改為 #6

教訓：HD 11 年 + 廣泛血管鈣化的病人，**足部風險常被忽略**——一般科 follow-up 不會主動評估遠端 perfusion。**主動把 self-monitoring 寫進 wiki = 把醫療系統的 blind spot 變成病人自己的常規流程**。

## [2026-06-08] update | 足部血管 nuance：左 CFA stenosis 為何強化右側移植選擇

User query：「那我的意思是如果考慮足部血管狀態，移植要放在右邊還是左邊？」

更精細的問題：是不是左 CFA 有 stenosis 反而是「放左側」（用較差的、保留好的）的理由？

**答：不是。左 CFA stenosis 反而 disqualify 左側、強化右側選擇**。

**核心 framing**：移植腎接合 external iliac、跟同側腳共用主幹動脈 → 兩個 trade-off 要同時考慮：
1. Graft inflow 品質：好 inflow → graft 即時好；差 inflow → 急性 thrombosis 風險高
2. Steal phenomenon 對同側腳：低 resistance 移植腎「偷」遠端血流 → 腳灌流可能減

**右側 vs 左側比較**：
- 右：✅ 無 stenosis → graft inflow 好；右腳 baseline 好 → steal 可承受
- 左：⚠️ Moderate stenosis → graft inflow 邊緣；左腳 baseline 已 borderline → steal 可能推到 critical limb ischemia
- → 接左側雙重風險（graft 急性 thrombosis + 左腳缺血）

**反向 counterargument「保留好的給未來」為什麼錯**：
- 第一次成功率優先於第二次保險
- 「保留」沒有生物意義（血管不會因「沒用」保持年輕）
- Graft 放較差側 = 自找麻煩
- 二次移植本來就常規放對側、不需保留

**新增 sub-section 於 `analysis_prognosis_without_transplant` 解剖障礙段**：
- 標題「🩸 足部血管 nuance：左 CFA stenosis 為何強化右側選擇（第 7 個因子）」
- 核心解剖事實 + ascii 圖
- 兩個 trade-off 對照表
- 反向 counterargument 4 個反駁
- 個案 7 factor fit（含新增第 7 因子）
- 術後監測重點 4 項
- 對話框架更新版（含足部血管 nuance）

教訓：「正確的論證」不只是 default 規則，還要能**對 push-back 給出 evidence-based 反駁**。User 一個 sophisticated 的反向思考問題，揭露了 wiki 之前的 6-factor framing **缺乏對「為什麼不接左」的明確論證**——只說「右側 favorable」沒明確說「左側 reinforced disqualified」。

---

## 2026-06-09 — AVG PTA #2 整合進 wiki（健保快易通 detailed report）

**事件**：今天早上葉聰賜醫師（地區醫院）執行 AVG PTA。健保快易通 7:25-7:26 retrieve 到 detailed structured report。

**處置細節**：
- Graft type: ✓ Graft + ✓ Loop（Left forearm loop AVG, A at Radial side）
- Pre-diagnosis: AV shunt stenosis
- Indication: ✓ **High venous pressure** ☐ Acute thrombosis ← 關鍵：surveillance 抓到 pre-thrombotic
- Anesthesia: 2% Xylocaine 1ml local（**無 Dormicum** — 比 2/2026 更輕度的麻醉？或本來就 local-only）
- Procedure: Access from AV fistula over left forearm with micro puncture under echo guide
- Lesion site: ✓ **in-graft + ✓ graft-V junction**（graft-A junction NOT involved）
- Lesion type: **90% Stenosis**
- Balloon: **Mustang 7.0×80 mm @ Maximal 20 bar**
- Aspiration thrombectomy: No
- Blood loss: 5ml
- Diagnosis: ESRD s/p Left forearm AVG s/p PTA
- Patient stable: Yes / Specimen: No / Result: **Success**
- 下次回診: **2026/10/13 (一) 12:00**

**最關鍵 finding**：跟 2026/02 PTA 是 **EXACTLY 同一位置 + 同一狹窄 %**：
- 位置：in-graft + graft-V junction（兩次都是）
- 狹窄：90%（兩次都是）
- 處置：Balloon dilatation（兩次都是）
- 間隔：~4 個月

→ 不是新位置惡化，是 **restenosis cycle**（neointimal hyperplasia 反覆增生於同樣 venous outflow + in-graft）。預示 AVG 進入「frequent maintenance」階段。

**Wiki 三處更新**：
1. `analysis_master_timeline` —
   - 6/9 PTA #2 row（新增於 6/4 之後）
   - 10/13 follow-up（預定 row 新增）
   - 「額外通路維護」section 從單行升級為 2-PTA 對比表 + restenosis cycle warning
2. `analysis_cad_contribution §C AVG` —
   - 標題 framing 從「2/2026 PTA」改成「**2 次 PTA at SAME sites in 4 個月**」
   - 加入 2 PTA 對比表
   - 介入升級表：5 個 priority items（vein mapping / surveillance US / cutting balloon or DCB / timing threshold / 移植 timing 整合）
3. `analysis_hospitalization_timeline` —
   - 新增「AVG 通路維護處置（非住院、day-procedure）」section（在「兩院系統議題」前）
   - 強調 day-procedure 不算住院但對通路壽命管理至關重要

**10/13 葉醫師回診對話框架**（寫進 §C 介入升級表）：
1. Vein mapping（評估右前臂 / 上臂備用 site）
2. Surveillance ultrasound 縮短間隔
3. Cutting balloon / drug-coated balloon (DCB) 考慮
4. 下次 PTA 間隔 < 3 個月 → 立即啟動 backup access
5. 跟移植時程整合（AVG 何時 abandon vs catheter bridge）

教訓：health passport (健保快易通) 比衛教單詳細很多。結構化 report 揭露 indication、balloon spec、lesion site checkbox 等衛教單不會列的關鍵欄位。**下次任何處置都應該等健保快易通資料上來再 finalize wiki**，避免基於片段資訊做錯誤推論。

---

## 2026-06-22 — Crestor → Cretrol combo（rosuvastatin + ezetimibe）整合進 wiki

**事件**：今天松禾診所將冠脂妥 10 mg → **脂瑞妥 (Cretrol) 10/10 mg combo**。User 初講「換藥」我以為 generic swap，websearch 確認**是 add-on（ezetimibe 10 mg 加入）**。

**Cretrol = SHARP-style combo**：rosuvastatin 10 mg + ezetimibe 10 mg 同一顆，健保給付（條件：statin 單方 3 個月未達標）。

**Drug details**:
- Dose: 10/10 mg QD
- Timing: 中午飯後（同舊 Crestor）
- 健保 vs 自費: 健保（暗示 Crestor 單方 LDL 100 未達 < 70 secondary prevention target）
- 醫生說明 target LDL: 無
- 下次抽血: 2026/07/02（松禾月度）

**對 wiki 既有 paradigm 的張力（誠實面對、不改 paradigm 結論）**：
- `concept_hd_cad_paradigm` 主張 HD subgroup statin/ezetimibe benefit 弱（4D/AURORA negative、SHARP HD subgroup NS）
- `cad_contribution §7` 之前寫「LDL 100 不需嚴控」「Q4 加 Ezetrol 議題降級」
- 松禾的 prescribe 表面違反——**但用 secondary prevention rationale 可 defensible**：
  - Post-LCX-PCI 2023 + RCA CTO + 2025/08 SSS=16 active ischemia
  - paradigm 主要針對 primary prevention HD
  - HD + secondary CAD prevention 證據 thin 但**不是 evidence against**——是「evidence sparse」
- 健保 trigger 也合理：系統判定 Crestor 10mg 3 個月 LDL 100 ≠ < 70 → trigger combo

**Wiki 五處更新**：
1. `analysis_master_timeline`：
   - 6/22 用藥變更 row（含 paradigm tension 提示）
   - 7/2 預定抽血 row（追蹤重點：LDL + LFT/CK）
2. `analysis_iatrogenic_factors`：
   - 病人用藥表 line 26: 冠脂妥 → 脂瑞妥 combo（含 strikethrough 標記變更）
   - 用藥狀態更新日期改為 2026/06/22、ezetrol mystery 解決
3. `analysis_cad_contribution §7 LDL`：
   - 標題從「❌ LDL 100 不需要嚴控」改為「LDL 100 議題已被 prescriber 解決 (2026/06/22 update)」
   - 加入 paradigm tension 分析 + 7/2 lab 出來後可問 dr 的三件事
4. `concept_hd_cad_paradigm`：
   - 新增「🔥 個案 prescribe 實況 vs paradigm」section
   - 加入 paradigm 適用情境 vs 個案實況 fit table
   - 加入「HD + secondary CAD prevention 細節」3-trial sub-analysis
   - **Meta 教訓**：「Wiki paradigm 永遠是 prior 不是 dogma」「先 default to prescriber 知道我不知道的、用 paradigm 框架追問細節而不是 challenge 對錯」
5. `analysis_refractory_idh_treatment_plan`：無需更新（無 med list、藥單在 iatrogenic）

**7/2 lab 出來後三件事可問 dr**:
1. Target LDL 是 < 70 還是 < 55？
2. 若已達標，是否考慮回歸單方 statin（簡化用藥）？
3. Cretrol 對 Ca-P 軸無作用——是否考慮平行加 non-Ca binder（ferric citrate 首選）？

**Meta 教訓 #1**：「換藥」這個詞可以是 generic swap 也可以是 add-on/upgrade，**永遠 websearch 確認成分**而不是 assume。
**Meta 教訓 #2**：Wiki paradigm vs prescriber 衝突時，**先假設 prescriber 有 context 我沒有**，用 paradigm 結構去**追問**而非 challenge。

---

## 2026-06-22 — Anuric 病人基線寫進 master_timeline（修正衛教模板誤套）

**觸發事件**：我在 6/22 Cretrol 衛教 monitoring 寫「**肌肉酸痛 / 暗色尿** → 立刻告知（CK rhabdomyolysis 風險）」。User 指出「**我已經沒有尿很久了**」。

**失誤分析**：
- 病人 ADPKD ESRD 11 年透析、雙腎 TAE 後嚴重萎縮（TKV 3,407 → 1,030 mL）、膀胱 atrophic（2026/06/04 CT 證實）→ anuria 是 baseline、不是新狀態
- 我套用了**非 ESRD 病人**的標準 statin rhabdo 衛教模板（"暗色尿/myoglobinuria"），對 anuric 病人完全 N/A
- Wiki 之前**只在 log.md line 699 順帶提過一次** anuria（CT 膀胱 atrophic context），**沒有寫進病人 baseline section** → 我自己也容易忘

**修正內容**：
1. `master_timeline 病人 baseline` table 加兩行：
   - 尿量: **無尿 anuric**
   - 臨床 implication: 任何「watch your urine」衛教不適用
2. **本 log 永久教訓**：給 anuric 病人的 monitoring/衛教模板**永遠去掉尿液訊號**

### Rhabdo monitoring 給 anuric ESRD 病人的正確版本

| 訊號 | 一般病人 | anuric ESRD 病人 |
|------|---------|----------------|
| 暗色尿 / myoglobinuria | ✅ 早期 marker | ❌ N/A |
| 寡尿 oliguria | ✅ AKI signal | ❌ N/A（baseline 就無尿）|
| 肌肉酸痛 / 無力 / 腫脹 | ✅ | ✅ **主要 subjective marker** |
| 抽筋（要跟 IDH 抽筋區別）| 有點難 | ✅ 若性質改變 / 加重 → 警訊 |
| HD 中高 K spike（突發、跟飲食不符）| — | ✅ **muscle breakdown release K → HD 監測獨有 marker** |
| CK 例行 lab | 6-12 週 | **建議併入月度抽血**（無尿液訊號要更密 lab）|
| LDH / AST 同步上升 | confirm | ✅ |
| **目標**：開始 Cretrol 後 4-12 週測 CK 一次（7/2 松禾 lab 加進去）|

### Meta 教訓

衛教 / monitoring 模板都要先 check「**病人 baseline 是否使這個 marker 失效**」。anuric 是最常被遺漏的 baseline。其他類似 trap：
- 截肢病人 → 「對側下肢檢查」內容要調整
- 全身術後病人 → 「躺著休息」內容要調整
- 失明病人 → 「視力變化警訊」要替代成其他感官
- ESRD 病人 → 「腎功能 baseline」/「水分代謝」/「電解質」全套要重新校準

→ 永遠**先讀病人 baseline、再套衛教模板**。

---

## 2026-06-22 — §4 BB trial 失敗後的 alternatives 擴充：ivabradine 為主軸

**觸發**：User 問「concor 的問題怎麼辦？有短效型的替代藥物嗎」——指出 §4 Trial 失敗後選項 C「換不同 BB（譬如 metoprolol succinate）」框架有洞：(1) succinate 也是長效跟 Concor 同問題、(2) 思維框架限於「換 BB」而非「換非 BB 達同樣目的」。

**核心洞察**：BB 不耐受**本質是 IDH 怕降 BP**。換一個「只降 HR 不降 BP」的藥就解決矛盾——這正是 ivabradine 的 mechanism profile。

**Wiki 三處更新**：

1. `iatrogenic §4 Trial 失敗後的下一步選項` table 從 4 個選項擴成 6 個：
   - 原 A/B 不變
   - 原 C 拆成 **C1 短效 BB**（metoprolol tartrate 非 succinate）、**C2 ivabradine**、**C3 ranolazine/trimetazidine**
   - 原 D 不變
   - 新推薦序列：**C2 > D > C1 > A/B/C3**

2. `iatrogenic §4.5 Ivabradine 為什麼是 textbook answer` 新增 section：
   - 機轉特性 vs 你的需求 fit table（7 項）
   - 健保給付條件 check：✅ Concor 6/4 失敗已 demonstrate「BB 不耐受」、SSS=16 = stable angina active ischemia
   - 跟 cardiologist 對話框架

3. `iatrogenic §4.6 RCA CTO PCI 才是 root cause 解` 新增 section：
   - 強調換藥都是 patch、PCI 才是 root cause
   - C2 ivabradine 定位為「PCI 評估期的 bridge therapy」

4. `cad_contribution HFpEF §第二` 更新：
   - 標題「❌ Bisoprolol trial 失敗」→「**❌ Bisoprolol trial 失敗 → ⭐ 換 Ivabradine 取代**」
   - 加上「新方向 2026/06/22：考慮 ivabradine」框架
   - 強調本質矛盾：BB 同時 ↓HR + ↓BP；HFpEF 要前者、IDH 怕後者
   - 真正 root cause 解：7/29 → RCA CTO PCI

5. `master_timeline 2026/07/29 預定 row` 更新：
   - 加上「同次心內訪談主動提出 ivabradine 取代 Concor」

**對話框架**（已寫進 §4.5）：

> 「Concor 1.25 mg QOD trial（5/19-6/4）IDH 加重已停。但我仍有 HFpEF（E/A 0.62）+ active reversible ischemia（SSS=16）需要 HR 控制 + 抗 ischemia 保護。能不能考慮 ivabradine 取代 BB？它只降 HR、不降 BP，理論上對我的 IDH 是 BB intolerant 後的 ideal alternative。健保『stable angina + BB 不耐受』應該給付。同時等 7/29 重複 SPECT 看 RCA CTO PCI 是否啟動——若 PCI 成功，可能根本不需要慢性 anti-anginal 藥物。」

**Meta 教訓**：之前 §4 Option C「換不同 BB（譬如 metoprolol succinate）」是**思維框架被「BB」這個藥物類別綁住**的錯誤——當一類藥失敗，要 step back 問「**原始 indication 用什麼藥物機轉達成？有沒有別的 mechanism 可達同樣目的？**」。Ivabradine 是「pure HR reducer」這個 mechanism 的代表，跨出 BB 類別才看得到。

---

## 2026-06-22 — 沛暢實際停藥日校正：5/19 處方 → ~6/01 實際 cessation

**User correction**：「沛暢大概六月初就停了」——揭露 wiki 多處將 **5/19 處方日**當成**停藥日**的錯誤。實際 cessation ~2026/06/01。

**藥動分析**：dipyridamole IR t½ 10-12 hr → 6/01 停藥到 6/4 IDH 變嚴重，只洗掉 3-5 個 t½ = **~75-90% 清除**。「停沛暢的 IDH 改善效益」尚未完全顯現就被 Concor + Ca↓ + Hb↓ 三重壓力蓋過。

**對 §4 多因素 IDH 惡化假說的影響（強化、不是反證）**：
- 原本「停沛暢應該改善但效果不夠抵銷」 → 校正為「停沛暢效益**來不及登場**」
- 這**強化**了「Concor 不是 6/4 IDH 惡化的單獨主因」的判斷
- 6/4 那個時點的 net effect = (Concor 已 16 天 peak) + (Ca/Hb 中度下降) + (沛暢 wash-out 才 3 天) → 結局必然惡化

**對 7/13 evaluate timing 的影響**：
- 原 7/13 是「5/19 + 8 週」的計算
- 校正：「~6/01 + 8 週 = ~7/27」，跟 **7/29 重複 SPECT 同一週**
- → **合併到 7/29 心內訪談**討論 dipyridamole trial-off decision（留 / 停 / 升 Aggrenox ER）

**Wiki 五處更新**：
1. `iatrogenic 用藥狀態更新` line 46: 加「處方 stop 5/19 → 實際 cessation ~6/01」+ 藥動 implication
2. `iatrogenic §4 multi-factor IDH 惡化 table`: 「停沛暢」行從「中等抵銷」改為「部分潛伏」+ 結尾「來不及登場」
3. `master_timeline 5/19 row`: 加「實際 cessation ~6/01」括號
4. `master_timeline 7/13 預定 row`: 「~~7/13~~ → 7/27」+ 註明合併到 7/29 SPECT 訪談
5. `master_timeline 目前用藥 dipyridamole 行`: 「2026/05/19 停藥」改為「處方 stop 5/19、實際 cessation ~6/01」

**Meta 教訓 #1：處方日 ≠ 實際停藥日**——病人手上有庫存藥、心理慣性、或漸進式減量都會讓 actual cessation 落在 prescription date 之後。wiki 直接寫「2026/05/19 停藥」是**將處方事件當成行為事件**的誤判。下次處方變更落 wiki 時必問「**你是當天就停、還是還會吃完手上的？**」。

**Meta 教訓 #2：藥動分析要算到「事件時點還剩幾個 t½」**——不是粗略「停了就好」。dipyridamole 12 hr t½，到 6/4（停 3 天）約 75-90% 清除，**不是 100%**。任何「停 X 改善 Y」的推論都要驗證 t½ 計算。

---

## 2026-07-04 → 2026-07-14 — 松禾 7/4 lab 整合進 wiki（Option A：確認數據先落地）

**事件**：user 提供 7/4 松禾月度抽血兩份 PDF（大安聯合檢驗所 A 檢 panel）。核心發現：

### 🚨 Critical
- **K 6.6 HH**（雙 High flag）：一個月 +1.6（vs 6/4 5.0），pre-HD、long interval Sat 未到終點 → active CAD SSS=16 下 arrhythmia substrate
- **P 6.3 H**（vs 5.6 in 6/4，vs 4.6 in 4/9）：KDOQI < 5.5 未達，binder 明顯不足

### ✅ Good news
- **Hb 12.9**（+1.7 vs 6/4 11.2）：大幅回升，達 KDIGO 上緣
- **Ca 8.9**（+0.4 vs 6/4 8.5）：持續從停 vit D nadir 回升
- **ALT 10 / AST 11**：Cretrol 換藥 12 天肝毒性初步 clear
- **Platelet 458**（−289 vs 6/4 747）：缺鐵反應性 thrombocytosis 回落
- **Albumin 4.3**（+0.5 vs 6/4 3.8）：營養回升

### ⚠️ Persistent
- 缺鐵 markers 未解：MCV 73.4 L / MCH 20.4 L / MCHC 27.9 L / RDW 21.0 H
- iron-restricted erythropoiesis 型態明顯（新舊 RBC 混雜）

### ❌ 松禾 A panel 沒抽的關鍵 lab（framing 重點）
- **LDL** — Cretrol 換藥後主 KPI，但 A 檢不含
- **CK** — anuric 病人唯一 statin rhabdo objective marker
- **iPTH** — 6/4 是 28.6，trajectory 未知
- **TSAT / Ferritin / Iron / TIBC** — iron decision 基礎

→ **8/4 需主動請松禾加測**，這是 A 檢 panel 的**盲區**。Meta：即使規律月度 lab，「A 檢 panel」有固定內容，重大 event（換藥、trend 需追蹤）時要主動說「加測 X」。

**Wiki 更新（5 處）**：

1. `master_timeline`：
   - 7/2 預定 row → 7/4 實際 row（含 K/P/Ca/Hb/LFT/URR 全部要點 + ❌ 未測 4 項標註）
   - 加 8/4 預定 row（主動請求加測 LDL/CK/iPTH/TSAT）
   - 加「🔥 2026/07/04 松禾 A 檢 update」sub-section（生化 + 血液 兩個 6/4 vs 7/4 對照表 + 未測列表 + 三個 immediate 議題）

2. `iatrogenic §6 高血鉀`：
   - 標題從「✅ 已大幅改善」→「🚨 2026/07/04 復發 K 6.6 HH（framing 再次升級）」
   - K trajectory table 加 7/4 6.6 HH row
   - 加重風險組合（active CAD + LCX-stent + RCA CTO + HFpEF）
   - 8/4 五項介入表（飲食 review / 透析液 K / Lokelma / Patiromer / acidosis check）
   - 跟 §7 binder decision 的 interaction 分析（citrate 對 acidosis 益處、ferric citrate 首選判斷不改變）

3. `iatrogenic §7 換 binder`：
   - 問題定位 5 → 6 項
   - 原「磷已控制良好 P=4.6」翻轉為「🔥 2026/07/04 update：P 6.3 H → binder 明顯不足需要升級」
   - 缺鐵 6/4 明確化 + 7/4 未解對照更新
   - 新增 第 6 項「2026/07/04 兩個 converging 硬觸發」（P 6.3 + MCV 73/RDW 21 → ferric citrate 完美 fit）

4. `cad_contribution §B 高血鉀`：
   - K trajectory 完整版（3/19 → 7/4）
   - 強調 7/4 是 pre-HD long interval → Mon HD 前更高
   - 8/4 或提早跟松禾談的 4 項介入

5. `cad_contribution §7 LDL`：
   - 追蹤 plan 更新：~~7/2~~ → 7/4，但 A 檢**沒抽 LDL / CK**（!）
   - ALT/AST 正常 = 肝毒性初步 clear、第一安全門檻過關
   - 8/4 lab 加測 + 出來後 4 個 dr 問題（原 3 個 + 「LDL 有沒有降到 < 70?」）

**校正紀錄**：初稿寫「ferric citrate 有輕度 K 上升可能」——**這是錯誤**。citrate 代謝為 bicarbonate → 改善 metabolic acidosis → K 進入細胞內。ferric citrate 對 K 是**中性或略有幫助**、不是 worsen。已在 §6 內 correction。

**Meta 教訓**：
1. **Panel 盲區**：規律月度 lab 有固定 panel，重大 event 時必須主動加測。
2. **Framing 翻轉要即時**：wiki §7 之前寫「磷已控制良好 P=4.6」，7/4 P 6.3 直接翻轉「不需要 binder 升級」的結論——不校正會誤導後續決策。「已穩定」的結論永遠有時限。
3. **不要 spillover assumption**：ferric citrate 對 K 的影響應用機轉推論而非直覺（「鐵劑會不會影響 K？」直覺 unclear，機轉分析 citrate → HCO3 → K 進細胞 = 有益）。用機轉推論、驗證後再落 wiki。

---

## 2026-07-30 — NTUH 7/29 cardiac visit lab 整合進 wiki（Option A 先落地確定數據）

**事件**：user 提供 2026/07/29 健保快易通 comprehensive lab（cardiac-focused panel，跟 松禾 A 檢完全不同 → 判斷為 NTUH 7/29 cardiac SPECT day 相關 lab）。

### 🎉 三個大 wins

**Win 1: LDL 60 — Cretrol combo 完美達標**
- 100 (4/9 baseline) → 60 (7/29) = **−40 mg/dL、達 secondary prevention < 70**
- 甚至 borderline < 55 aggressive target
- 超越文獻預期 −25~30 → 實際 −40
- **松禾 6/22 換藥決策 empirical vindicated**
- paradigm tension（HD subgroup evidence sparse）由 outcome data 解決

**Win 2: CK 60 — Cretrol 肌肉安全 clear**
- Normal range 30-200 → 60 完全正常
- + ALT 11 → rhabdomyolysis 零跡象
- 之前 wiki 擔心 anuric 沒尿色 marker（6/22 log meta 教訓）→ CK 現在給 objective 證據解除警報

**Win 3: K 6.6 → 5.3 管理成功（3 週控制）**
- 6/4: 5.0 → 7/4: 6.6 HH → 7/23: 5.0 → 7/29: 5.3
- 未升級到 arrhythmic event（active CAD substrate 下高風險 window 度過）
- **松禾具體介入手段 ⏳ pending user 補充**

### ⚠️ 兩個新關注

**A. Hb 12.9 → 10.9（−2.0 大幅回落）**
- 可能：iron depletion / ESA 減 / dilutional (NT-proBNP 614 hints volume) / 隱形出血
- MCV 73.5 / MCH 20.2 / MCHC 27.5 仍全 low → iron-restricted 未解
- **8/4 松禾 lab 必查 TSAT / Ferritin**、**啟動 ferric citrate 更急迫**

**B. NT-proBNP 614（HFpEF baseline 建立）**
- HD 病人 baseline 常 500-3,000 → 614 相對輕度
- 跟 E/A 0.62 HFpEF physiology 一致
- 第一次量測、無 baseline 可比、下次追蹤建立 trend

### 順便的好消息
- HbA1c 5.4 明確非糖尿病
- T-CHO 148 → 116（改善）、TG 222 → 187（改善）
- HDL 32 low（HD baseline，無有效藥物補救）
- Lp(a) 10.2 極低（低 CV 遺傳風險）
- RDW 21 → 19（略改善）
- Platelet 458 → 397 完全 normalize

### 7/29 沒抽（等 8/4 松禾）
- P（磷）、Ca、Albumin、ALP、BUN、Ferritin/TSAT、iPTH、AST
- 8/4 lab 新緊急項：**TSAT/Ferritin**（Hb −2.0 硬觸發）+ **P**（tracking after 7/4 6.3）

### 待補完（等 user）
- **⏳ 7/29 SPECT 結果** — SSS 是否降低？決定 RCA CTO PCI 啟動？
- **⏳ 7/29 心內對話** — ivabradine 提案 dr 回應？NT-proBNP 解讀？Cretrol 反饋？
- **⏳ 7/4 → 7/23 松禾 K 介入手段** — 飲食？透析液？Lokelma？

### Wiki 更新（5 處）

1. `master_timeline`：
   - 7/29 lab row（含 LDL/CK/K/Hb/NT-proBNP/HbA1c/lipid 全部要點）
   - 7/23 K interim row
   - 7/29 SPECT row 標「⏳ 結果待 user 補充」
   - 新增「🔥 2026/07/29 NTUH cardiac visit lab」大 sub-section：3 wins + 2 concerns + 完整生化/血脂/血液/心臟 marker 表 + 8/4 應做清單

2. `cad_contribution §7 LDL`：
   - framing 從「等結果」變「LDL 60 達標」
   - 加 7/29 完整 lipid panel + CK safety
   - dr 討論從 3 個問題升 4 個（含 HDL 32 lifestyle 問題）

3. `cad_contribution §B K`：
   - framing 從「復發、arrhythmia substrate」改為「management success case study」
   - K trajectory 完整版 6/4 → 7/29
   - Standing risk: 8/4 若 K > 5.5 = 需長期 solution 而非事件式

4. `iatrogenic §6 K`：
   - 標題「復發」→「spike → 已 recovered」
   - K table 加 7/23 5.0 + 7/29 5.3 rows
   - Standing question：無 daily maintenance 會不會 spike again

5. `concept_hd_cad_paradigm`：
   - 新增「🔥 2026/07/29 結果 update — paradigm tension resolved」段
   - Prediction vs Reality table（文獻 −25~30 → 實際 −40）
   - **重新校準 paradigm framing**：「HD primary prevention 加強推薦弱；**HD post-PCI secondary prevention 有個案 evidence 支持**」
   - 7/29 outcome 出來後 4 個 dr 問題（升級版）
   - Meta 教訓補強：Bayesian posture wins（若當初 challenge 就會錯過）

### Meta 教訓
1. **Panel 面向判斷 = 快速識別 lab context**：7/29 lab panel 內容（NT-proBNP + HbA1c + full lipid + CK）就足以推斷「這是 NTUH cardiac 相關」而非松禾月度。**panel 內容本身是 metadata**、告訴你哪個 provider ordering、什麼 clinical purpose。
2. **Outcome resolves paradigm tension**：wiki 6/22 update 誠實面對「表面違反 paradigm 但 secondary prevention rationale 可 defensible」的 tension，7/29 outcome (LDL 60) 由 empirical data resolve。這是「**paradigm 是 prior，data 是 posterior**」的實例。
3. **好消息 grouping 一次寫、壞消息獨立寫**：本次 wiki update 三個 wins 一起 highlight（LDL 60 / CK 60 / K recovered），但 Hb drop 跟 NT-proBNP 分開獨立 sub-section 各自展開——**good news benefit from grouping (reinforces confidence), bad news benefit from isolation (each gets full attention)**。

---

## 2026-07-30 — Kalimate 3/週為 松禾 7/4→7/23 K 6.6 spike 介入手段（user 補充）

**Event**：user 補齊「7/4 → 7/23 松禾 K 介入手段」= **加麗美粉 3 包/週**。Websearch 確認 = Kalimate = **Calcium Polystyrene Sulfonate (CPS)**、鈣型陽離子交換樹脂 K binder。

**臨床上正確且見效**：3 週控制 K 6.6 → 5.0，未升級 arrhythmic event。**但戰略上跟 wiki §7 換非鈣型 binder 的核心論證有 tension**——Kalimate 是**再多一個 Ca 釋出源**。

### Trade-off 分析（wiki §6/§7 已寫進）

| 面向 | Kalimate |
|------|---------|
| K management 短期 | ✅ 有效、cheap、familiar |
| Ca 負擔（vs §7 戰略）| ⚠️ 增加 ~30-90 mg/day 吸收（絕對量少但方向錯）|
| 長期 CV outcome | ⚠️ 加速 medial calcification（每個 Ca 源都推）|

### 替代 long-term options（8/4 lab 若 K 穩定就談 tapering，若 K 仍 > 5.5 就轉 Lokelma）

- **Lokelma (sodium zirconium cyclosilicate)**：Ca-neutral、⭐ **長期首選**
- Patiromer：也含 Ca 不解決 trade-off
- 透析液 K 2.0 → 1.5：零藥物、首選補強
- 飲食 K review：零藥物、必做基礎

### Wiki 5 處更新

1. `iatrogenic 病人用藥現況表` line 29 後: 新增 Kalimate row
2. `iatrogenic §6 K`：K management case study 加 Kalimate 具體 intervention + 「Kalimate 的 hidden trade-off — 再多一個 Ca 來源」新 section（Ca 來源 table）+ 8/4 松禾 talking points 升級版（Lokelma/Patiromer/透析液/飲食 options）+ Kalimate 何時停 decision tree
3. `iatrogenic §7 binder`：問題定位第 6 項從「2 個 converging trigger」升「**4 個 converging trigger**」（加 Hb 7/29 掉 −2.0 + Kalimate 新 Ca 源）。ferric citrate 定位「四合一：非鈣型 binder + 補鐵 + 減 Ca load + 為 Lokelma 替代 Kalimate 鋪路」
4. `cad_contribution §B K`：case study 加 Kalimate 具體 intervention + 「Kalimate 的 hidden long-term issue（cardiac 視角）」段（vascular calcification 加速視角）
5. `master_timeline 目前用藥表`：**日期從 2026/05/20 → 2026/07/30 confirmed**、Crestor row 更新為 Cretrol combo（含 6/22 換藥）、新增 Kalimate row、Concor row 加「⏳ ivabradine 提案待 7/29 心內回應」

### Meta 教訓
1. **Kalimate = 鈣型 K binder** 這個細節容易被漏——「K binder」聽起來中性，但「Calcium polystyrene sulfonate」揭露 Ca 源。**websearch 確認成分再套 clinical framework**，別假設 K binder 都是 Ca-neutral。
2. **短期 clinical 見效 vs 長期戰略對齊**：松禾用 Kalimate 是 SOP standard 且有效，但 wiki 的 Ca-P 軸 framework 提醒「這個藥選擇跟你 vascular calcification 大戰略反向」。**GP practice 面 clinical event、wiki 面 lifetime trajectory**——兩個都對、但需要 reconcile。
3. **8/4 talking point 升級 = 從「discussing」到「tapering」**：K management 事件成功後，wiki 給出的下一步不是「持續 Kalimate」而是「若 K 穩定則 tapering off + 轉 Lokelma」——**event-triggered acute intervention 不該預設變 chronic 用藥**。

---

## 2026-08-03 — 2026/07/29 SPECT dramatic improvement 整合 wiki (RCA CTO PCI evidence-based indication 消失)

**Event**：user 提供 NTUH 2026/07/29 SPECT 報告（Bruce exercise stress, Tc-99m MIBI）+ 確認 2025/08 也是 exercise stress (apples-to-apples comparison)。

### Headline: SD% 16% → 1.5% (−14.5%) massive improvement

| 參數 | 2025/08 | 2026/07/29 | Δ |
|------|---------|-----------|---|
| SSS | 16 (severe) | 4 (mild) | −12 |
| SS% | 16% | 5.9% | −10% |
| SDS | — | 1 | 極低 |
| **SD%** | **16%** | **1.5%** | **−14.5%** |
| Scars | — | 4% | 已死心肌 |
| Ischemia location | apex+基底前壁+側壁+下壁 (multi-territory) | mid-to-basal inferior only (single RCA territory) | 縮小 |
| LVEF stress/rest | — | 67% / 74% | 正常 |
| LV cavity | — | EDV 53/59 mL, ESV 17/16 mL | **very small → restrictive HFpEF** |
| Stress method | Exercise (Bruce) | Exercise (Bruce) | ✅ apples-to-apples |

### 改善多因素 hypothesis
1. 停沛暢 (~2026/06/01) — vasodilator 停 → 血管張力恢復
2. LDL 100 → 60 (Cretrol combo 6/22, 前 5 週) — plaque stabilization
3. DAPT 3 年 — 抗血栓成熟
4. 潛在 RCA CTO collateral 發展
5. K/Ca/P 較穩定 — microvascular 改善

### ⚠️ Caveat
- Submaximal stress (peak HR 79% max, dyspnea 提前終止)
- 需要 ≥ 85% 才 diagnostic maximal
- 可能 mild masking，但 16 → 4 遠超 noise range

### 🎉 Cascading implications

**1. RCA CTO PCI evidence-based indication 消失**
- ISCHEMIA trial + guidelines 需 > 10% ischemic burden 才 revasc benefit
- 你的 SD% 1.5% << threshold
- 4% scar (PCI 無法救) + 2% residual ischemia (太少不 justify)
- → 從「應該做」→「沒有 hard indication」

**2. Ivabradine 主 indication shift**
- 原本：HFpEF + active ischemia + BB intolerant
- 現在：**HFpEF (primary，restrictive small-cavity, extreme preload-sensitive) + BB intolerant**
- Anti-ischemia rationale 弱化
- 健保條件仍成立 (4% scar + 2% residual = stable CAD 診斷未消失)

**3. 移植 cardiac clearance 展望大幅改善**
- 三大關卡 landscape shift:
  - ① 心臟: severe barrier → mild barrier (最擋的變第二擋)
  - ② 免疫 PRA 44%: **現在成為最大 remaining barrier**
  - ③ 解剖: 仍是最好的
- **8/10 移植門診黃金 window** 主動 present SPECT 結果

**4. HFpEF picture quantified**
- LV EDV 53/59 mL, ESV 17/16 mL, SV 36-43 mL
- **restrictive small-cavity HFpEF**
- 完美 explain IDH 頑固: preload 稍降 = SV 大降 = BP 崩
- "EF was overestimated due to small LV cavity" 呼應 4/2026 echo

### Wiki 5 處更新

1. `master_timeline`:
   - 7/29 SPECT row 從「⏳ 待補」→ 完整結果
   - 新增 8/10 移植門診預定 row (黃金 window 第 1 天 + 3 個 talking points)
   - 新增 8/11 心內門診預定 row (黃金 window 第 2 天 + 4 個 talking points)
   - 新增大 sub-section「🔥 2026/07/29 SPECT 報告完整版」(對比 2025/08 完整表 + 改善多因素 + submaximal caveat + HFpEF quantified + cascading impact)

2. `cad_contribution 診斷資料表`:
   - 2025/08 SPECT strikethrough + 新增 7/29 SPECT row

3. `cad_contribution 簡答段`:
   - 「active progressing CAD」→「主要為 stable scar + minimal residual ischemia」
   - 「四維崩潰」→「三維崩潰 + CAD 為 modifier」
   - LV EDV 53/59 mL confirmed small cavity 用來 explain HFpEF preload-sensitive

4. `cad_contribution CAD 維度的關鍵更新`:
   - MAJOR 重寫: SPECT trajectory + 改善多因素 + RCA CTO PCI 定位翻轉 + nuances still valid + 移植 clearance implication
   - 8/11 talking point 加入

5. `iatrogenic §4.5 Ivabradine`:
   - 機轉 fit table 三個 rows 加 2026/07/29 update markers
   - 新增「🔥 Ivabradine 主 indication shift」段
   - Cardiologist 對話框架更新為 8/11 版本 (含 SPECT 結果 + RCA CTO PCI 反對意見)

6. `iatrogenic §4.6`:
   - 標題從「RCA CTO PCI 才是 root cause 解」→ ~~刪除~~ → 「RCA CTO PCI 已無 hard evidence-based indication」
   - 前版論證保留為 context，翻轉論證加入
   - Framing reversal implications: Ivabradine 不再是 bridge、CAD 藥物層無 upgrade path、治療重心轉 HFpEF + PTH/Ca/Hb 三軸、§7 換 ferric citrate 相對重要度升級
   - Caveats 保留等 8/11 dr 確認

7. `prognosis_without_transplant 三道關卡 table`:
   - ① 心臟 row 從「嚴重可逆缺血、需先處理」→「7/29 SPECT SD% 1.5% mild、可爭取 clearance」
   - 新增「三大關卡 landscape shift」段:
     - ①最擋的變第二擋
     - ②免疫成為最大 remaining barrier
     - ③解剖仍是最好的
   - 8/10 移植門診 golden window 動作提示

### Meta 教訓
1. **Apples-to-apples 比較確認前不要下結論**: 若 2025/08 是 pharmacological stress (patient on daily dipyridamole 沛暢) + 2026/07/29 是 exercise stress，SSS 差異可能是 test method artifact。**User 確認兩次都是 exercise 才敢說改善是真實**。
2. **Guideline threshold matters**: ISCHEMIA trial 10% ischemic burden threshold 是 RCA CTO PCI 定位翻轉的 hard evidence。「> 10%」是 hard number、不是 subjective judgment。**單一 lab number 可以 flip 整個治療策略框架**。
3. **好消息 cascade 的 wiki 責任**: 一個 SPECT dramatic improvement 影響 5 個 wiki 頁面、多個 framing 需 reverse。**大好消息比大壞消息更容易被 wiki 遺漏更新**（因為沒有 urgency 推）。要主動 audit cascade。
4. **黃金 window recognition**: 8/10 移植門診 + 8/11 心內門診 = 兩天內用同一個 SPECT 結果 leverage 兩個不同 clinical goals（active listing + treatment plan）。wiki 主動 flag 黃金 window 幫助 user prep 兩次 talking points。

---

## 2026-08-07 — 2026/08/06 松禾月度 lab 整合 (K taper 條件 + P/iron persistent)

**事件**：user 提供 2026/08/06 松禾 A 檢 panel。整體 trajectory 好——K 進一步穩定、Hb 又恢復。3 個月連續無 iron studies 的 gap 越來越明顯。

### 三個持續 good trend
- **K 4.5**（連續 3 次 < 5.5：7/23 5.0、7/29 5.3、8/6 4.5）→ **Kalimate taper 條件已滿足**
- **Hb 12.8**（10.9 → 12.8 恢復 +1.9）→ 7/29 drop 可能是 dilutional（NT-proBNP 614 呼應 volume 較滿）
- **Ca 8.7、ALT 11/AST 7、Alb 4.2、URR 69.6%** → 全部持續正常

### 一個 persistent problem
- **P 6.1**（vs 6.3 in 7/4）→ 略降但仍 > 5.5、佳立鈣 1,200 mg 明顯不夠
- **MCV 72.7 / MCH 20.1 / MCHC 27.6 / RDW 20.6** → iron-restricted pattern **3 個月未改善**
- **Platelet 550** → reactive thrombocytosis 波動

### 一個新 marginal observation
- **Glucose 105**（> 99 threshold, first time above）
- 但 HbA1c 7/29 = 5.4 明確非糖尿病 → 一次量測不緊急、觀察 trend

### Hb 波動 pattern 假說
- MCV/MCH/MCHC 全程都 low = iron-restricted 從未改善
- **假設**：EPO 力大、iron 供給 barely keeps up → Hb 一被稀釋（fluid overload）就掉、脫水就升
- 7/29 掉時 NT-proBNP 614 也高 → dilutional 而非真掉
- **關鍵未知：iron 儲備到底剩多少** → 3 個月都沒抽 TSAT/Ferritin

### ❌ 松禾 A 檢連續 3 個月 gap
- iPTH（6/4 後未追）、TSAT/Ferritin（6/4 後未追）、LDL（7/29 60、NTUH 抽的、松禾 A 檢沒有）、CK（同上）
- **8/11 心內門診 talking point**：主動要求加測、或 refer 腎科 order CKD-MBD panel

### Wiki 4 處更新

1. `master_timeline`：
   - 8/4 預定 row → 8/6 實際 row（含 K/Hb/P/Ca/Cretrol/Glucose 全 highlights + panel gap 標註）
   - 新增大 sub-section「🔥 2026/08/06 松禾 A 檢 update」（三 good trend + 一 persistent + Glucose 新觀察 + Hb 波動 pattern 假說 + panel gap 分析 + 8/10-8/11 talking points 加碼）

2. `iatrogenic §6 K`：
   - K trajectory table 加 8/6 4.5 row
   - Kalimate 何時停 section 新增「🔥 2026/08/06 update — Kalimate taper 條件已滿足」5 步 decision tree（3→2→1→0/週、每 2-4 週追 K、rebound 走 Lokelma 不加 Kalimate）

3. `iatrogenic §7 binder`：
   - 問題定位第 6 項四個 converging triggers update 為 8/6 lab data
   - P 6.3 → 6.1（連續 2 個月未達 target）
   - MCV / MCH / MCHC / RDW 3 個月數據 rows
   - 加 8/11 心內 talking point：「換 ferric citrate、心內不 order 就 refer 腎科」

4. `cad_contribution §B K`：
   - K trajectory 加 8/6 4.5 row + 註記「Kalimate taper candidate」

### Meta 教訓
1. **Kalimate taper 是雙贏 opportunity**：K 穩定 3 次 = taper 條件、每移除一個 Ca 源 = §7 戰略的 win。**不要因為「事件解決」就 default 變 chronic 用藥**。
2. **Panel gap 3 個月 = 系統性問題**：松禾 A 檢固定 panel 缺 iPTH/TSAT/Ferritin/LDL/CK 是 chronic gap、不是偶發。**得跨機構 solve**（心內 or 腎科 order CKD-MBD panel）而非期待松禾改 panel。
3. **波動 pattern 需要機轉假說 vs 隨機 noise**：Hb 4 個月內 4 次大幅上下、若沒 iron-restricted 假說就會被當成 noise。有機轉才能 predict + 有 action（8/11 要求 iron studies）。

---

## 2026-08-13 — 2026/08/10 FlowPRA 大幅下降整合 wiki (三大關卡全 essentially cleared)

**Event**：user 提供 2026/08/10 健保快易通 FlowPRA 4 個數值（門診完抽血、dr 8/10 未見結果）。User 確認我判讀順序：Class I 1% / MFI 289 / Class II 6% / MFI 301。

### PRA trajectory 大幅改善

| 時點 | Class I % | Class I MFI | Class II % | Class II MFI |
|------|----------|-----------|-----------|------------|
| 2026/03/02 | **44%** ⚠️ | 563 | 11% | 355 |
| **2026/08/10** | **1%** ✅ | 289 | 6% | 301 |
| Δ | **−43 pp** | −274 | −5 pp | −54 |

→ **免疫關卡從最大 remaining barrier → essentially cleared**。5 個月內大幅下降、無 desensitization intervention。

### 自然下降 mechanism hypothesis
1. Original sensitizing events (~2019 HD/permcath period) 已 7 年久遠
2. 無新致敏事件（男性 + 近期無輸血）
3. 免疫優勢抗體自然 wane
4. HD-related 免疫調節
5. Assay variability 貢獻部分

### 三大關卡 landscape (2026/08/13)

| 關卡 | 5 月 baseline | 8 月現況 | 狀態 |
|------|-------------|---------|------|
| ① 心臟 | SSS 16 severe | SD% 1.5% | ✅ cleared |
| ② 免疫 | PRA I 44% 中度致敏 | PRA I 1% | ✅ cleared |
| ③ 解剖 | TKV stable + 右側小 | 未變 | ✅ green light |

→ **三大關卡全 essentially cleared**——過去 11 年 waiting list 生涯前所未有的窗口。

### ⚠️ Tactical: dr 8/10 未見此結果

- 8/10 lab 是門診完才抽的、dr 訪談時尚未看到 PRA 1%
- **User 手上有 dr 尚不知的證據**
- **Next steps**: 下次移植門診主動 present、要求 active listing 加速評估

### Wiki 2 處更新

1. `master_timeline`:
   - 8/10 移植門診 row：從「預定」→「已完成、dr 立場待補」
   - **新增 8/10 FlowPRA re-test row**（含 4 個數值 + 免疫關卡 essentially cleared + tactical 註記）

2. `prognosis_without_transplant`:
   - 三大關卡 table：② 免疫 row 更新（44% → 1%、from barrier to cleared）+ ① 心臟 row 簡化為 essentially cleared
   - 更新「landscape shift」段：**8/13 版**——三大關卡全 essentially cleared
   - **新增大 sub-section「🔥 PRA 大幅下降 trajectory 分析 (2026/03 → 2026/08)」**：
     - PRA trajectory table (Class I/II % + MFI)
     - 5 個機轉 hypothesis
     - 6 個 next steps 建議（present lab + SAB + active listing + re-test frequency + cross-match + 活體 donor）

### Next steps 給 user 8/11 心內 + 下次移植門診

**下次移植門診 talking points（含 PRA）**：
> 「8/10 門診完抽的 FlowPRA 結果出來了——**Class I 從 44% 降到 1%**，Class II 從 11% 降到 6%。加上 7/29 SPECT SD% 1.5%、解剖 TKV stable 右側小——**三大關卡都 clear 了**。想討論：(1) active listing 加速？(2) 加做 SAB 精確 characterize 剩餘 6%？(3) PRA re-test 頻率？(4) 有 potential donor 時 cross-match 準備？(5) 活體 donor 評估？」

### Meta 教訓

1. **好消息 cascade 的 tactical 意義**：連續 3 個 win（LDL 60、SPECT SD% 1.5%、PRA 1%）不是 wiki 分別記錄就夠——需**主動整合成 tactical package** 帶去 dr 面前。**Wiki 是私人 evidence archive、需要 timely delivery 給 clinicians**。
2. **Timing insight — lab drawn after clinic**：8/10 抽血在門診後、dr 未見結果是 tactical advantage。**wiki 需要 track 這種 information asymmetry**，提示 user 主動 present。
3. **自然 PRA 下降是 documented 但少被討論的現象**：wiki 之前 default「PRA 不會自然下降、需要 desensitization」的 framing 是被 5 個月數據推翻的 prior。**paradigm 是 prior、data 是 posterior**（again）。

---

## 2026-09-11 — 2026/09/10 lab: Iron 3 月 gap 補齊揭露 catastrophic 缺鐵 + URR 首次 < target

**Event**：user 提供 2026/09/10 lab。**這次 panel 終於包含 iron studies** — 補齊 6/4 之後 3 個月的 gap。結果揭露絕對嚴重缺鐵 + Hb sustained drop + URR 掉出 target。

### 🚨 Iron studies 4 個 parameters 全部同向 — 絕對嚴重缺鐵

| 項目 | 6/4 | **9/10** | Δ |
|------|-----|---------|---|
| **Ferritin** | 35.3 | **6.9** | catastrophic drop (target > 100) |
| Iron | 20 | 18 | 持續 low |
| TIBC | 287 | 339 | 升高 = transferrin 找不到鐵 |
| **TSAT** | 7.0% | **5.3%** | 更嚴重 (target > 20%) |

→ 3 個月 Hb 波動 pattern 的機轉終於實證確認：**iron 儲備完全空、EPO 力大但無鐵可用**。

### 🩸 Hb 開始 sustained drop（非 dilutional）
- 12.9 → 12.8 → 11.5 (9/10 = −1.3 vs 8/6)
- MCV/MCH/MCHC 全部更差（70.1 / 19.0 / 27.1）
- **上次 8/6 Hb 12.8 恢復很可能是 dilutional artifact**（NT-proBNP 614 呼應 volume 較滿時 Hb 假高）
- Iron 空的本體事實從未變

### 🚨 URR 62.7% 首次 < 65% target
- 7/4: 68.5% → 8/6: 69.6% → **9/10: 62.7%**
- **懷疑 AVG access recirculation**（6/9 PTA #2 same-site restenosis pattern，剛好 3 個月又到）
- 需排 access ultrasound

### 其他
- K 5.3 stable
- P 5.9（略降但仍 > 5.5、3 個月連續 fail target）
- Ca 9.0、ALT 10/AST 7 Cretrol clear、Glucose 86 恢復正常
- LDL/CK/iPTH **仍未測**

### 🎯 對 8/10 移植 window 的 hidden threat（新 framing）

- 三大關卡全 clear 是 8/10 拍攝的照片
- **Iron 惡化 = 可能反向摧毀 ② 免疫 clear 狀態**：
  - Hb 若持續掉到 8-9 → 需輸血 → **高機率 PRA 反彈**
  - 8/10 PRA I 1% 一夕逆轉
- **PRA 1% 有 hidden expiration date（跟 Hb 掉的速度耦合）**
- → 8/10 window 從「值得 push、但不急」→「**必須加速 leverage before 需輸血**」
- **Iron 是首要 protect PRA window 的動作**

### Wiki 4 處更新

1. `master_timeline`：
   - 9/10 lab row（Iron 4 項 + Hb + URR + P + missing LDL/CK/iPTH）
   - 新增大 sub-section「🔥🚨 2026/09/10 月度 lab update — Iron panel 3 月 gap 補齊、揭露 catastrophic 缺鐵」：iron 4 表 + Hb trajectory + 電解質 + 腎功能 + 血脂 + 肝功能 + 4 immediate issues + 移植 window hidden threat + 下次門診 top 2 priorities

2. `iatrogenic §6 K`：
   - K trajectory 加 9/10 5.3 row（Kalimate taper 建議暫緩觀察一次）

3. `iatrogenic §7 binder`：
   - 問題定位第 6 項「4 converging triggers」→「**now-critical urgency**」
   - 加入 Ferritin 6.9 catastrophic drop + Hb sustained drop + URR fail
   - 加入「移植 window hidden threat」framing
   - 建議 **ferric citrate PO + IV iron 平行**（PO 吸收慢、Hb 已 sustained drop 需 IV 快補）

4. `cad_contribution §B K`：
   - K trajectory 加 9/10 5.3 row

5. `prognosis_without_transplant`：
   - 新增段「🚨 2026/09/11 window 急迫性升級 — Iron 惡化 = hidden modifier barrier」
   - Before/after 9/10 tactical implication 對照
   - 下次移植門診雙 present（PRA/SPECT + Ferritin/iron urgent action）

### Meta 教訓
1. **Panel gap 補齊後、假說被 iron studies data 實證**：wiki 之前 hypothesis「Hb 波動是 iron-restricted」→ 9/10 lab 直接 confirm。**假說有 hypothesis 才會有 confirmable data、gap 補齊的價值 = 假說被 test 掉**。
2. **Good news 有 hidden expiration date**：8/10 PRA 1% 不是 permanent。任何 win 都要 **check「什麼會讓它 revert」**——這次是輸血 → PRA 反彈的 coupling。
3. **URR 下降 = access flow 警訊**：ESRD 病人 HD 效率變差時 always 想到 access（recirculation）。6/9 PTA #2 restenosis pattern 每 4 個月 → 又到時間了。
4. **「Iron 是 preserve PRA window 的動作」** — 這是 wiki cross-axis reasoning 的一個例子：iron 表面是 §7 binder 議題、但對 ② 免疫關卡有 protection 功能。**wiki 的價值是 catch 這種 cross-domain coupling**。

---

## 2026-09-24 — 新增 concept_tae_adpkd_mechanism.md（TAE 教學頁）

**觸發**：user 問「TAE 為什麼可以讓我的 TKV 變小？水泡還會繼續長嗎」——之前 wiki 有 TAE 事件記錄但沒有 mechanism 教學頁、每次被問到都需要 re-explain。

**新頁內容 (concept_tae_adpkd_mechanism.md)**：
- TAE 4 個縮小機轉：(1) 缺血性萎縮 (2) 停止液體分泌 (3) 阻止細胞增殖 (4) 纖維化塌陷
- Timeline：立刻無變化 → 3-6 個月開始 → 1-2 年大部分完成 → 進入 plateau
- 個案數據：3,407 → 1,030 mL（-69.8%）超越 typical -50-70% 上限
- 「囊腫還會繼續長嗎」分 4 塊：已 TAE 原生腎不會、未完全 embolize 殘餘極少、肝囊腫會慢慢長（多囊肝 Grade II）、移植腎不會
- 3 個 direct implications for transplant：(1) 不需 pre-transplant nephrectomy (2) 右髂窩選擇加強 (3) 移植腎不會被 ADPKD 侵犯
- Meta 觀察：2019 TAE 是 6 年後 leverage 為 transplant candidate 的 keystone

**Cross-link 更新（3 處）**：
1. `analysis_prognosis_without_transplant §ADPKD 巨腎`：加 concept_tae_adpkd_mechanism 連結
2. `analysis_hospitalization_timeline §TKV 變化軌跡`：加 blockquote 指向 concept 頁
3. `index.md`：Concepts 段新增第 6 個 concept + last updated 日期 + Pages 25 → 26

**引用 3 篇文獻**：Ubukata 2007、Sakuhara 2015、Suwabe 2018（TAE 對 ADPKD volume reduction 的 canonical 論文）

**Meta 教訓**：
1. **教育型問題 = concept page opportunity**：user 問 mechanism 而非 update data 時，答完直接 offer 存成 concept page。未來被同樣問題再問時、直接 point 到 concept 頁而非 re-explain。
2. **Wiki 有 fact accumulation vs mechanism explanation 兩種頁面**：analysis + timeline = fact，concept = mechanism。教學價值最高、也最容易被反覆需要。

---

## 2026-11-09 — 2026/10/08 + 2026/11/05 松禾月度 lab（健康存摺）

**Event**：user 提供健康存摺截圖。初次提供 11/05 完整 + 10/08 僅 4 項；後追加 10/08 完整 panel（CBC + 生化 + 電解質全組）。

### 關鍵發現：10→11 月之間有明確介入

10/08 的 P **6.2**（比 9/10 更高）+ Platelet **650**（近期最高）→ 11/05 P **4.2** + Platelet **480** = **斷崖式改善**。10 月中到 11 月初之間一定有介入，最可能是 **ferric citrate 啟動**（同時解釋 P↓ + Platelet↓ + Ca 9.1→8.6）。

### 四個正面變化

1. **P 6.2→4.2**：斷崖式達標（連續 5 個月 fail → 首次 < 5.5）
2. **URR 62.7→69.2→74.0**：HD 效率逐月穩定回升（非一次跳躍）
3. **Platelet 650→480**：10 月 peak 後明顯下降
4. **Hb 11.3-11.5 穩定 2 個月**：未再 sustained drop

### 仍未改善

- MCV/MCH/MCHC 完全未動 = iron-restricted erythropoiesis 本體未變
- RDW 22.0→22.6 = anisocytosis 更嚴重

### 關鍵 gap — 兩大指標仍空白

- **Iron studies（Ferritin/TSAT）**：9/10 Ferritin 6.9 catastrophic 後 2 個月未追蹤
- **iPTH**：6/4 的 28.6 後**半年**未追蹤，停 vit D 策略效果完全不知

### Wiki 更新

1. `analysis_master_timeline`：在 9/10 段前新增「2026/10/08 + 2026/11/05 松禾月度 lab update」段——包含完整 3 個月對照（9/10 vs 10/08 vs 11/05）：血液、電解質、肝功能、腎功能 4 表 + 介入時間推斷 + 綜合評估 + 下次 priorities
2. `analysis_master_timeline`：新增「三個月趨勢綜合分析（9/10→10/08→11/05）」含 URR 計算表（62.7→69.2→74.0%）、磷+Ca×P 變化（56.4→36.1）、iron-restricted erythropoiesis 評估、三大改善+三大盲區結論、下次 lab 預期觀察項
3. `analysis_master_timeline` Master Timeline 表：新增 10/08 + 11/05 兩列（9/10 已有），含 P 首次達標、URR 74%、ferric citrate 推斷等摘要
4. `img/trend_*.png`（4 張）：URR 趨勢、P+Plt 雙軸圖（含 ferric citrate 介入標註）、RBC indices 柱狀圖（含正常值線）、Ca×P 柱狀圖（含高風險線）——嵌入三個月趨勢分析段

## [2026-12-13] update | 2026/12/10 月度 lab + 2026/12/01 腦部 MRI

**來源**：健康存摺截圖 115/12/10 lab（完整 panel + iron studies + iPTH）+ 腦部 MRI（開單 115/06/09、實際檢查 115/12/01、報告 115/12/13 上傳）

### 關鍵發現

- **Iron studies 終於回歸**：Ferritin 6.9→33.4（~5 倍回升、補鐵有效），但 TSAT 5.3→6.6%（仍極低、鐵卡在儲備端無法進入造血），可能需評估 IV iron
- **iPTH 31.8**：停 vit D 半年，28.6→31.8 僅升 3.2——可能是 PTX 後永久性 relative hypoparathyroidism，autoimplant 分泌能力有限
- **MCV/MCH/MCHC 首見微升 + RDW 首次下降**：iron-restricted erythropoiesis 開始改善的早期信號
- **P 4.5 連續 2 月達標、URR 73.7% 維持、K 4.1 大幅改善、Glucose 98 回正常**
- **腦部 MRI（12/01 實際檢查）vs 2023/12**：ADPKD 動脈瘤 screening 仍陰性、白質變化穩定無進展（3 年）

### Wiki 更新

1. `analysis_master_timeline` Master Timeline 表：新增 12/10 lab 列 + 12/01 brain MRI 列
2. `analysis_master_timeline`：新增「2026/12/10 松禾月度 lab」段——含完整數據對照表、iron studies 解讀（Ferritin↑ 但 TSAT 卡住）、iPTH 解讀（停 vit D 半年效果微弱、可能永久性 relative hypoparathyroidism）
3. `analysis_master_timeline`：新增「2026/12/01 腦部 MRI/MRA」段——含完整報告、與 2023/12 比較表

## [2026-12-13] analysis | 四個月趨勢綜合分析（9/10 → 10/08 → 11/05 → 12/10）

新增「四個月趨勢綜合分析」段至 `analysis_master_timeline`，含：
- 11 月預測回顧驗證表（MCV↑ ✅、Ferritin ❌ 僅 1/3 target、TSAT ❌、iPTH ❌、Glucose ✅）
- URR plateau 分析（連續 3 月 73-74%）
- Iron studies 瓶頸分析（Ferritin ~5x↑ 但 TSAT 僅 +1.3pp → oral iron 效率可能不足）
- iPTH 停滯分析（停 vit D 7 月僅升 3.2 → 可能 autoimplant 天花板）
- 血液學首見改善信號（RDW 首降 22.6→21.8、MCV/MCH 微升）
- 電解質全面穩定（K 4.1 四個月最佳、Glucose/Uric acid 回正常）
- 三層結論：已到位 / 正在改善 / 仍卡住（IV iron 加量討論 + iPTH new normal 討論）

## [2026-12-13] update | iPTH ~30 確認為永久狀態 + 鐵補充方式修正

**關鍵更新**：
- `analysis_refractory_idh_treatment_plan`：結論全面修訂——iPTH 回升策略從「最關鍵」降級為「已完成但達天花板」，治療目標從「根治」轉為「在 iPTH ~30 前提下最大化代償」；新增策略進度總表；adynamic bone disease 長期監控
- `analysis_master_timeline`：修正鐵補充來源——病人目前無口服鐵，Ferritin 回升來自透析中 IV iron（非 ferric citrate 的鐵成分）；TSAT 在 IV iron 下仍 6.6% 的解讀改為評估加大劑量/頻率
