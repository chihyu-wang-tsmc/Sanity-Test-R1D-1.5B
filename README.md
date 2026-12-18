# Sanity-Test-R1D-1.5B

Hugging Face 資料集 [sail/Sanity-Test-R1D-1.5B](https://huggingface.co/datasets/sail/Sanity-Test-R1D-1.5B) 的完整複本。整份 0.3 MB，一個 repo 放得下，沒有分 part。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 檢查 RL 演算法用的 MATH 題 |
| 訓練步驟 | 文字 RL |
| 規模 | 1,460 題 |
| 用到的訓練框架 | Molt 的 FlashREINFORCE 和 REINFORCE-K 範例 |
| 授權 | MIT |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `Sanity-Test-R1D-1.5B/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[sail/Sanity-Test-R1D-1.5B](https://huggingface.co/datasets/sail/Sanity-Test-R1D-1.5B)，revision `86dc8b97bf26b1f6b6465baa95f5f38a4193c36a`，2026-12-18 下載，收錄 4 個檔案、276,561 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`Sanity-Test-R1D-1.5B/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 1,391 | Sanity-Test-R1D-1.5B |
| `test/aime_2024.parquet` | 14,352 | Sanity-Test-R1D-1.5B |
| `test/aime_2025.parquet` | 14,499 | Sanity-Test-R1D-1.5B |
| `train/math_1460.parquet` | 246,319 | Sanity-Test-R1D-1.5B |

另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 還原

下載後 `Sanity-Test-R1D-1.5B/` 就是原本的資料集，可以直接讀：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/Sanity-Test-R1D-1.5B.git
cd Sanity-Test-R1D-1.5B
sha256sum -c SHA256SUMS
```

合併後的 `Sanity-Test-R1D-1.5B/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./Sanity-Test-R1D-1.5B")` 讀，或直接讀裡面的檔案。
