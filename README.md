# GEOQA_R1V_Train_8K（GEOQA-8K）

Hugging Face 資料集 [leonardPKU/GEOQA_R1V_Train_8K](https://huggingface.co/datasets/leonardPKU/GEOQA_R1V_Train_8K) 的完整複本。整份 58.4 MB，一個 repo 放得下，沒有分 part。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 幾何題，從 Geo170K 過濾而來 |
| 訓練步驟 | ⑦ RL |
| 規模 | 8,031 題 |
| 用到的訓練框架 | EasyR1、ms-swift、TRL（蒸餾） |
| 授權 | 頁面沒標示 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `GEOQA_R1V_Train_8K/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[leonardPKU/GEOQA_R1V_Train_8K](https://huggingface.co/datasets/leonardPKU/GEOQA_R1V_Train_8K)，revision `9a9df3e7e9b444fb53f845cd0f3e75e201d939ce`，2026-12-18 下載，收錄 2 個檔案、58,374,446 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`GEOQA_R1V_Train_8K/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 502 | GEOQA_R1V_Train_8K |
| `data/train-00000-of-00001.parquet` | 58,373,944 | GEOQA_R1V_Train_8K |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 還原

下載後合併分割檔：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/GEOQA_R1V_Train_8K.git
cd GEOQA_R1V_Train_8K
for p in $(find GEOQA_R1V_Train_8K -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `GEOQA_R1V_Train_8K/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./GEOQA_R1V_Train_8K")` 讀，或直接讀裡面的檔案。
