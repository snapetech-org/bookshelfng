---
category: security
audience: operators
area: dependencies
action: none
breaking: false
---
Refresh the frontend dependency resolutions so `yarn audit` reports no advisories. Stylus 0.64.0 and its patched glob/minimatch chain replace the vulnerable glob 7 tree, terser is on 5.51.4, and the remaining glob and minimatch advisories are pinned to patched releases. `dotnet list package --vulnerable --include-transitive` reports no vulnerable packages.
