A browser-based cache simulator built with JavaScript that demonstrates LRU (Least Recently Used) and MRU (Most Recently Used) eviction policies.

It allows users to interactively perform cache operations and visualize cache behavior in real time, making abstract caching concepts easier to understand.

The simulation is designed to reflect the access order caching, means every read operation will change the node position.

The cache hit,miss and eviction is shown through popups for clear understanding


--User Interface--

The UI is intentionally kept simple and intuitive:

Select an eviction policy (LRU / MRU).

Set cache capacity.

Perform put operations using: key,value.

Perform get operations to access cache entries.

Observe real-time updates and eviction behavior visually.

Each cache entry is rendered dynamically, with hover tooltips displaying its key.
