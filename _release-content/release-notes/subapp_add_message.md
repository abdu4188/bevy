---
title: "SubApp::add_message schedules the message update system"
authors: ["@abdu4188"]
pull_requests: [23780]
---

When you call `SubApp::add_message` the sub-app registers the message resource but does not schedule the update system so the double-buffered intra-frame message epoch rotation never advances and consequently every message that is ever written into the sub-app's `Messages<T>` resource is retained in the back buffer in perpetuity which manifests as monotonically increasing buffer cardinality and stale cursor reads downstream, and now `add_message` additionally wires the message update system into the sub-app's first schedule so the buffer turnover proceeds as expected.
