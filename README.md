# leosoft-ci-mirror

Public CI mirror. It contains ONLY workflow files — no source, no keys,
no binaries. Workflows check out private repositories with read-only
deploy keys stored as Actions secrets, run tests/builds there, and
upload results as artifacts. Repository names, build/test targets and
credentials are supplied via Actions secrets and are not written here.
