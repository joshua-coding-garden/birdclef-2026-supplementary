# BirdCLEF+ 2026 — Supplementary (實驗與補充資料)

核心 pipeline 見主 repo: [birdclef-2026-route-b](https://github.com/joshua-coding-garden/birdclef-2026-route-b)

本 repo 包含開發過程中的實驗性腳本、失敗嘗試、補充文件，**均未直接使用於最終提交**。

## 實驗性訓練腳本

| 檔案 | 說明 |
|---|---|
| `train_mlp_local.py` | 原始 3-variant ablation (Linear/MLP/Focal)，被 `train_5fold.py` 取代 |
| `eval_domain_auc.py` | 分析 train_audio vs soundscape 各自的 AUC |
| `train_sed.py` | SED (Sound Event Detection) 架構實驗 |
| `train_hgnet_distill.py` | HGNetV2 知識蒸餾實驗 |
| `train_proto_ssm.py` | Prototypical Network + SSM 實驗 |
| `exp_proto_ssm/` | Proto 實驗的獨立目錄 |

## 外部資料腳本

| 檔案 | 說明 |
|---|---|
| `download_inat.py` | iNaturalist 音檔下載 |
| `download_xc.py` | Xeno-canto 音檔下載 |
| `process_anuraset.py` | AnuraSet 資料處理 |
| `extract_external_embeddings.py` | 外部音檔 Perch embedding 提取 |

## 實驗模型權重

| 檔案 | 說明 |
|---|---|
| `mlp_best.pt` | 原始 ablation 最佳模型 (Variant B) |
| `sed_best.pt` | SED 實驗最佳權重 |
| `hgnet_best.pt` | HGNet 蒸餾實驗權重 |

## 文件與圖表

- `SPEAKER_SCRIPT.md` — 簡報講稿
- `PHASE3_SUBMIT_GUIDE.md` — Phase 3 提交步驟指南
- `kaggle_討論整理.md` — Kaggle 論壇優化方向整理
- `architecture*.svg` — 各種詳細度的架構圖
- `*_results.json` — 各實驗的結果數據
- `*_curves.png` — 訓練曲線圖
