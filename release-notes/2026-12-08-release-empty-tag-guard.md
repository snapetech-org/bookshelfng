---
category: fixed
audience: operators
area: release-pipeline
action: none
breaking: false
---
Manual release-build dispatches without a tag now skip the release jobs instead of failing, so an empty dispatch cannot start a partial release.
