# leosoft-ci-mirror

Public CI mirror. It contains ONLY workflow files — no SDK source, no keys,
no binaries. Workflows check out the private SDK repos with read-only
deploy keys stored as Actions secrets, run the tests/builds there, and
upload results as artifacts. Free Actions minutes are unlimited on public
repos; the private repos stay private.

Secrets (Actions secrets, never committed):
- `GEM200_DEPLOY_KEY` — read-only deploy key for leosoft-tw/secsgem-demo
- `AOI_DEPLOY_KEY` — read-only deploy key for leosoft-tw/leosoft-aoi-sdk
