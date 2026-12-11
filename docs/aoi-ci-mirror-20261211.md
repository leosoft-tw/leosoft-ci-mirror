# AOI 公開 CI 鏡像 — 經手記錄（2026-12-11）

## 做了什麼

- 在公開倉庫 leosoft-tw/leosoft-ci-mirror 新增 `.github/workflows/aoi-ci.yml`（分支 `feat/aoi-ci-mirror-20261211`，未合併）。
- 工作流程以 GEM200 鏡像 `gem200-ci.yml` 為底改寫：用唯讀 deploy key secret `AOI_DEPLOY_KEY` checkout 私有倉庫 leosoft-tw/leosoft-aoi-sdk，不含 SDK 原始碼、金鑰或二進位檔。
- 觸發方式只有 `workflow_dispatch`，輸入 `ref` 可選分支／tag／SHA（預設 `main`），用來測 AOI 任一分支。
- 矩陣：`ubuntu-latest` + `windows-2022`（windows-latest 已改 VS18，沿用 tesseract 任務的 windows-2022 釘選）。
- 步驟：安裝 .NET 8.0.426／10.0.402（與 AOI `global.json`／`ci-linux.yml` 釘選一致）、Python 3.12、tesseract（Linux 用 apt，Windows 用 choco，MarkingOcrTests 需要）；建置 `LeoSoft.Vision.sln`（Release）；跑 `tests/LeoSoft.Vision.Tests` 的 net8.0 與 net10.0（Test 授權通道，TRX 紀錄）；用 AOI 自帶的 `scripts/verify-vision-trx.py` 驗 TRX 完整性；上傳 reports 為 artifact（保留 14 天）。
- 沒有動到現有的 `gem200-ci.yml` 與 `tesseract-msvc.yml`。

## 為什麼

- 私有倉庫 GitHub Actions 免費額度已用完（2026 年 12 月），公開倉庫 Actions 免費無上限；AOI 還沒有公開 CI 鏡像，GEM200 已有。
- 對照來源：AOI 私有倉庫 `.github/workflows/ci-linux.yml`（Vision 建置＋測試指令）與 `.github/workflows/geometric-windows.yml`（Windows 上 choco 裝 tesseract）。

## 測試指令與結果

- 本機：`python3 -c "import yaml; yaml.safe_load(...)"` 驗 YAML 通過。
- GitHub 觸發：`gh workflow run aoi-ci.yml --ref feat/aoi-ci-mirror-20261211 -f ref=main`（見下方結果）。

## workflow_dispatch 執行結果

- 未能觸發。原因：GitHub 只允許 dispatch 存在於預設分支（main）上的 workflow；`aoi-ci.yml` 目前只在 `feat/aoi-ci-mirror-20261211` 分支上，API 回 404（`gh workflow run aoi-ci.yml --ref feat/aoi-ci-mirror-20261211` 與 REST `POST .../actions/workflows/aoi-ci.yml/dispatches` 皆 404；`gh api .../actions/workflows` 清單確認只有 GEM200 與 Tesseract 兩個 workflow）。
- 沒有 run id。需先把此分支合併到 main（任務目前要求不合併），合併後再以 `gh workflow run aoi-ci.yml -f ref=main` 觸發。

## 還沒做完的事

- 未合併（依任務要求不合併）；是否合併到 mirror 的 main、由里歐決定。
- 此鏡像只跑 Vision 測試，未含 Barcode／Licensing／DeepLearning／Integration／EndToEnd 測試（私有倉庫 geometric-windows.yml 有跑全套）；如需全套再擴充。

## 下一位接手要知道什麼

- 觸發前 workflow 檔必須已存在於要跑的分支上（`--ref` 指向該分支）。
- `AOI_DEPLOY_KEY` secret 已存在於 mirror 倉庫；若 checkout 失敗，先查 secret 是否仍有效，不要把金鑰寫進倉庫或文件。
- Windows 務必用 `windows-2022`，不要改回 `windows-latest`（VS18 問題，見 commit d4b8103）。
