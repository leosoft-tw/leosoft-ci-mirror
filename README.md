# leosoft-ci-mirror

公開的 CI 鏡像倉庫，只有 workflow 和文件，**沒有任何 SDK 原始碼、金鑰、憑證、二進位檔**。

## 為什麼有這個倉庫

- SDK 倉庫（leosoft-aoi-sdk、secsgem-demo、gem300-sdk）是私人的，原始碼不能公開。
- 私人帳號的 GitHub Actions 免費額度用完了（2026-12 期間 $12/$12，100%），工作流程一啟動就 3 秒失敗，連機器都分不到，要等額度重置。
- 公開倉庫的 Actions 分鐘免費無限用，所以用這個公開倉庫跑 CI，SDK 倉庫繼續保持私人。

## 怎麼運作

- workflow（`.github/workflows/gem200-ci.yml`）用唯讀部署金鑰（secret `GEM200_DEPLOY_KEY`，只讀 secsgem-demo）把私人倉庫 `leosoft-tw/secsgem-demo` 簽出，再跑它自己的 `scripts/ci.sh`（Test 通道，net8.0 + net10.0）。
- 部署金鑰的私鑰只存在 GitHub Actions secret 裡，絕對不在 git 歷史裡。
- 測試報告上傳為 artifact（`reports-ubuntu-latest` / `reports-windows-latest`）。

## 怎麼觸發

- 推任何 commit 到這個倉庫的 `main` 就會跑（預設測 secsgem-demo 的 `master`）。
- 手動指定版本：Actions → GEM200 CI (mirror) → Run workflow → 填 `ref`（分支、tag 或 commit SHA）。

## 目前狀態

- 只有 GEM200（secsgem-demo）的 pilot。AOI 和 GEM300 的鏡像還沒建。
- 部署金鑰：`ci-mirror-gem200-readonly`（唯讀），2026-12-07 建立。
